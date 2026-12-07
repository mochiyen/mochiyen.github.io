---
layout: post
title: "File Upload to RCE"
date: 2026-12-03
categories: [Cybersecurity]
---

## Overview

While checking my study loan information, I noticed something unusual. One of the images associated with my account was being served from a third-party domain. Out of curiosity, I decided to investigate the domain and see how the application handled uploaded images.

After exploring the domain, I discovered that the directory responsible for storing student images was publicly accessible. This led me to investigate the upload functionality further.

Although the functionality was intended for image uploads only, I discovered that its file type restrictions could be bypassed. Even more interestingly, the application returned an error when I attempted to upload a PHP file, but the response suggested that the file had already been uploaded.

What initially looked like a simple file upload issue turned out to be a much more serious vulnerability, eventually leading to remote code execution on the server.

## Steps to Reproduce

### 1. Identify the File Upload Directory

I started by inspecting the image URL associated with my account. After identifying the domain and upload path, I navigated through the directory structure until I reached:

`/upload/images/`

![Image URL Inspection](/assets/images/posts/2026-12-03-file-upload-rce/poc_01.png)
*Figure 1: Inspecting the image URL and identifying the upload directory.*

To my surprise, the directory was accessible without authentication. This exposed the location where student images were stored and gave me an opportunity to investigate how the upload functionality worked.

### 2. Investigate the File Upload Restrictions

Next, I attempted to upload a PHP file to determine whether the application properly enforced file type restrictions.


![Image URL Inspection](/assets/images/posts/2026-12-03-file-upload-rce/poc_02.png)
*Figure 2: Inspecting the image URL and identifying the upload directory.*

![Image URL Inspection](/assets/images/posts/2026-12-03-file-upload-rce/poc_03.png)
*Figure 3: Inspecting the image URL and identifying the upload directory.*

The application returned the following response:

```html
<html>
    <head>
        <title>Upload, Resize and Crop an Image with PHP - http://www.codeofaninja.com/</title>
    </head>
<body>
<br />
<b>Deprecated</b>: Function ereg_replace() is deprecated in
<b>C:\inetpub\wwwroot\domain\upload\images\libs\img_upload_resize_crop.php</b>
on line <b>93</b><br />
<div>uploads/yencute.php</div>
<strong>Error:</strong> The upload was stopped due to an invalid file extension - files are not supported
```

At first glance, the application appeared to have rejected the upload because PHP files were not supported.

However, one particular part of the response caught my attention:

`uploads/yencute.php`

Why would the application return the uploaded file's path if the upload had actually been rejected?

This made me suspect that the file might have been moved to the upload directory before the extension validation was performed.

### 3. Verify the Uploaded File

I decided to investigate further by accessing the returned file path directly.

To my surprise, the PHP file was accessible, despite the application reporting that the upload had failed.

This suggested that the file extension validation was not preventing the file from being stored on the server.

### 4. Validate Remote Code Execution

After confirming that the uploaded PHP file was accessible, I proceeded to validate whether the server would execute the uploaded PHP code.

The test was successful, and I obtained command execution under the following Windows account:

`NT AUTHORITY\IUSR`

![Image URL Inspection](/assets/images/posts/2026-12-03-file-upload-rce/poc_04.png)
*Figure 4: Inspecting the image URL and identifying the upload directory.*

This confirmed that the issue was not merely an unrestricted file upload. The application allowed an uploaded PHP file to be executed by the web server, resulting in remote code execution.

## Root Cause

After investigating the application, I found the following code in the image upload handling functionality:

```php
// Do upload / move image to target path
if (move_uploaded_file($img_tmp_name, $target_path)) {

    // add uploaded file to $this->source_file
    // for resize function quick access
    $this->source_file = $this->uploadTo . basename($img_name);
}
```

The use of `move_uploaded_file()` itself is not inherently vulnerable. The problem lies in how the application handles the uploaded file and performs its validation.
Based on the observed behaviour, the file was moved to the target directory before the application properly enforced its file extension restrictions.

As a result, an invalid file extension could trigger an error message without preventing the uploaded file from being stored.

Additionally, the uploaded files were stored in a publicly accessible directory where PHP execution was permitted.
These weaknesses combined to create a path from unrestricted file upload to remote code execution.

## Remediation

The following security improvements should be implemented:

1. **Implement Server-Side File Validation:** Validate uploaded files before moving them to the destination directory. Do not rely solely on client-side validation or file extensions.

2. **Use an Allowlist:** Only permit explicitly approved file types, such as JPEG and PNG. Validate the actual file content using appropriate MIME and file signature checks.

3. **Enforce Validation Before File Storage:** Reject invalid files before calling `move_uploaded_file()` to ensure that rejected files are never stored.

4. **Store Uploads Outside the Web Root:** Where possible, store uploaded files in a directory that cannot be accessed directly through a web browser.

5. **Disable Script Execution:** Configure the web server to prevent PHP and other server-side scripts from executing inside upload directories.

6. **Avoid Exposing Internal Errors:** Disable PHP error display in production environments and log detailed errors internally instead.

7. **Implement Access Controls:** Restrict access to upload functionality and ensure that only authorized users can upload or manage files.



### A Little Takeaway

I also had a similar experience during a penetration testing engagement for a client, where the application returned an error message indicating that the file upload had failed. 

In this case, the application returned a `406 Not Acceptable` response with a *Failed to upload* message. At first, it looked like the upload had been rejected. However, another part of the response indicated that the file had actually been saved on the server.

This was a good reminder that an error message does not always tell the full story. Sometimes, an operation may have already been completed even though the application reports a failure.

**So, whenever you encounter an error during security testing, don't immediately assume the operation failed. Verify what actually happened on the server before drawing a conclusion.**
