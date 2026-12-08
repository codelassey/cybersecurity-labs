# File Upload Vulnerabilities

File upload functionality is a common feature in web applications, allowing users to upload images, documents, and other files. However, when upload functionality is not properly secured, it can introduce serious security vulnerabilities... likeee serious ones!

An application may attempt to validate uploaded files by checking their extensions, MIME types, or contents. These checks are not always sufficient. Depending on how the application processes, stores, and serves uploaded files, an attacker may be able to bypass upload restrictions, manipulate file paths, or upload files that execute server-side code, oh yes.

I explored these vulnerabilities on PortSwigger. The labs gave me practical experience investigating upload requests, manipulating filenames and file contents, bypassing validation mechanisms, and exploiting weaknesses that could lead to remote code execution.

This README.. um you know, its just the README for everything I covered in this path lol.

## Objectives

Through the practical labs, I aimed to:

- Understand how insecure file upload functionality can introduce security vulnerabilities.
- Investigate how applications validate uploaded files.
- Identify weaknesses in file extension, MIME type, and content-based validation.
- Explore techniques for bypassing file upload restrictions.
- Understand how path traversal can affect the storage location of uploaded files.
- Investigate how server configuration can influence the execution of uploaded files.
- Explore how polyglot files and filename obfuscation can bypass upload restrictions.
- Understand how insecure file uploads can lead to remote code execution.
- Learn practical measures for securing file upload functionality.

## Labs Completed

The following table contains the labs I completed, with links to their individual write-ups.

| Lab | Description |
|---|---|
| [Content-Type Restriction Bypass](content-type_restriction_bypass.md) | Bypassed file upload restrictions by manipulating the Content-Type value of an upload request. |
| [Remote Code Execution via Web Shell Upload](rce_via_web_shell_upload.md) | Explored how an insecure file upload feature can be leveraged to upload and execute a web shell. |
| [Remote Code Execution via Polyglot Web Shell Upload](Remote_code_execution_via_polyglot_web_shell_upload.md) | Used ExifTool to embed PHP code in the metadata of a genuine JPEG image, creating a polyglot file that could pass image validation and execute server-side code. |
| [Web Shell Upload via Extension Blacklist Bypass](Web_shell_upload_via_extension_blacklist_bypass.md) | Uploaded a malicious `.htaccess` file to change how Apache handled an alternative file extension, bypassing the PHP extension blacklist. |
| [Web Shell Upload via Obfuscated File Extension](Web_shell_upload_via_obfuscated-file_extension.md) | Used a URL-encoded null byte to bypass file extension validation and upload a PHP web shell. |
| [Web Shell Upload via Path Traversal](Web_shell_upload_via_path_traversal.md) | Exploited path traversal in the filename parameter to upload a PHP web shell outside the intended upload directory. |

## Key Concepts and Techniques Learned

Working through these labs helped me understand several techniques and security concepts associated with file upload vulnerabilities.

- **Content-Type Manipulation:** Modifying the Content-Type header in an upload request to test whether the application relies on client-supplied MIME types for validation.
- **Extension Validation Bypass:** Investigating weaknesses in how applications validate file extensions.
- **Extension Blacklist Bypass:** Exploiting weaknesses in blacklist-based validation and server configuration to execute files with alternative extensions.
- **Filename Obfuscation:** Using techniques such as URL encoding and null-byte injection to exploit inconsistent filename handling.
- **Path Traversal:** Manipulating filenames to influence where uploaded files are stored.
- **Polyglot Files:** Creating files that satisfy the structure of one file format while containing content that can be interpreted differently by another component.
- **Server-Side Code Execution:** Exploiting insecure upload handling to execute PHP code on the server.
- **Web Shells:** Uploading scripts that allow interaction with the server and access to files beyond the intended application functionality.

## Tools Used

| Tool | Purpose |
|---|---|
| Burp Suite | Intercepting, inspecting, and modifying HTTP requests during file upload testing. |
| Chrome | Interacting with the target applications and observing uploaded files. |
| ExifTool | Inspecting and modifying image metadata, including embedding PHP code in image comments. |
| Hackvertor | Encoding and transforming payloads during testing. |
| Kali Linux | Providing a penetration testing environment for practical exercises. |

## How to Prevent File Upload Vulnerabilities

Securing file upload functionality requires more than checking whether a filename ends with an allowed extension. Applications should implement multiple layers of validation and ensure uploaded files cannot be used to execute malicious code.

Some important security measures include:

### 1. Use an Allowlist for File Extensions

Applications should explicitly define the file extensions they accept instead of relying on a blacklist of known dangerous extensions.

For example, if an application only needs to accept images, it should allow only the required formats, such as `.jpg`, `.jpeg`, and `.png`.

However, extension validation should not be the only security measure.

### 2. Validate File Content

Do not rely solely on the Content-Type header supplied by the client, as it can be manipulated.

Applications should inspect uploaded file contents using reliable server-side validation mechanisms. Where appropriate, use trusted image-processing libraries to decode and re-encode images.

### 3. Generate Filenames on the Server

Avoid using filenames supplied directly by users.

Generate unique filenames on the server and safely handle or discard the original filename. This reduces the risk of path traversal, filename manipulation, and other attacks involving user-controlled paths.

### 4. Prevent Execution of Uploaded Files

Uploaded files should be stored in locations where server-side script execution is disabled.

For example, an application should not allow uploaded PHP files to execute simply because they are stored in a directory accessible through the web server.

### 5. Restrict Server Configuration Files

Prevent users from uploading files that can modify server configuration, such as `.htaccess` files, into directories where those configurations are honored.

Web server configuration should also explicitly restrict script execution in upload directories.

### 6. Normalize and Validate Filenames

Applications should consistently decode and normalize filenames before validation and storage.

Reject filenames containing null bytes, path traversal sequences, or other unexpected characters. Validation and file handling should use the same normalized filename to avoid inconsistencies.

### 7. Store Uploaded Files Outside the Web Root

Where possible, store uploaded files outside the web-accessible directory.

If users need to access uploaded content, serve it through a controlled application endpoint that verifies authorization and returns the file using an appropriate content type and safe response headers.

### 8. Apply Least Privilege

The web server process should operate with only the permissions it needs.

Uploaded files should not be able to access sensitive system files or application resources beyond the permissions required by the application.
