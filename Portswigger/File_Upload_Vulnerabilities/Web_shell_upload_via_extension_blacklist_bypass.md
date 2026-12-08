# Web Shell Upload via Extension Blacklist Bypass

## Objectives

To solve the lab, upload a basic PHP web shell and use it to retrieve the contents of `/home/carlos/secret`. Submit the retrieved secret using the button provided in the lab banner.

The lab provides the following credentials for logging in to your account:

```text
Username: wiener
Password: peter
```

## Background

This lab contains a vulnerable image upload function. The application uses a blacklist to block certain file extensions, including PHP. However, this defense can be bypassed because of a fundamental flaw in the blacklist configuration.

The objective is to exploit this weakness to upload a PHP web shell using an alternative file extension and execute it on the server.

## Tools Used

- Burp Suite
- Chrome

## Methodology

I started by logging in to the application as Wiener and attempting to upload a PHP script designed to read the contents of `/home/carlos/secret`.

The PHP payload was:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

However, the application rejected the upload and returned the following message:

```text
Sorry, php files are not allowed
Sorry, there was an error uploading your file.
```

I also noticed from the HTTP response that the application was running on an Apache server.

![](media/File_Upl4/img1.jpg)

### Uploading a Malicious `.htaccess` File

Since the application was blocking PHP files based on their extensions, I decided to investigate whether I could influence how Apache handled files with alternative extensions.

I forwarded the original upload request to Burp Suite Repeater and modified the filename parameter to:

```text
.htaccess
```

I then changed the `Content-Type` header to:

```http
Content-Type: text/plain
```

Next, I replaced the file contents with the following Apache configuration directive:

```apache
AddType application/x-httpd-php .kl3rf
```

This directive maps the `.kl3rf` extension to the `application/x-httpd-php` handler, allowing Apache to treat files with that extension as PHP scripts, provided the relevant PHP handler is enabled and the directory permits this configuration.

I sent the modified request, and the application indicated that the `.htaccess` file had been uploaded successfully.

![](media/File_Upl4/img2.jpg)

### Uploading the PHP Web Shell with an Alternative Extension

Having uploaded the `.htaccess` file, I returned to the original request used to upload the PHP script.

This time, I changed the filename from:

```text
exploit.php
```

to:

```text
exploit.kl3rf
```

I left the PHP payload unchanged:

```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
```

![](media/File_Upl4/img3.jpg)

The application accepted the file because its extension was no longer on the PHP blacklist.

### Accessing the Uploaded Web Shell

After uploading the file, I refreshed the page to trigger a request for the uploaded content. I then located the corresponding `GET` request for `exploit.kl3rf` in Burp Suite.

![](media/File_Upl4/img4.jpg)

The response contained the contents of `/home/carlos/secret`, confirming that the uploaded PHP script had been executed successfully.

I extracted the secret from the response and submitted it using the button provided in the lab banner.

![](media/File_Upl4/img5.jpg)


## Results

- Identified that the application used an extension blacklist to block PHP uploads.
- Successfully uploaded the malicious `.htaccess` file.
- Used an Apache `AddType` directive to associate an alternative file extension with the PHP handler.
- Bypassed the PHP extension blacklist by uploading the web shell as `exploit.kl3rf`.
- Accessed the uploaded script and retrieved the contents of `/home/carlos/secret`.
- Successfully submitted the secret and completed the lab.

## Reflection

Initially, the application rejected the `.php` extension, but that restriction did not prevent me from uploading server-side code using another extension. 

By uploading a malicious `.htaccess` file, I was able to influence Apache's handling of files within the upload directory and associate an alternative extension with the PHP handler.

One important takeaway is that file upload security should not depend solely on blocking known dangerous extensions. Applications should use strict allowlists, generate filenames on the server, and store uploaded files outside directories where server-side code can execute.

