# Web Shell Upload via Obfuscated File Extension

## Objectives

To solve the lab, upload a basic PHP web shell and use it to retrieve the contents of `/home/carlos/secret`. Submit the retrieved secret using the button provided in the lab banner.

The lab provides the following credentials for logging in to your account:

```text
Username: wiener
Password: peter
```

## Background

This lab contains a vulnerable image upload function. The application uses file-extension validation to restrict uploads to JPG and PNG files. However, this restriction can be bypassed using a classic filename obfuscation technique.

## Tools Used

- Burp Suite
- Chrome

## Methodology

As usual, I started by logging in to the application as Wiener and attempting to upload a PHP script designed to retrieve the contents of `/home/carlos/secret`.

![](media/File_Upl5/img1.jpg)

As shown above, the application rejected the upload and returned the following response:

```text
Sorry, only JPG & PNG files are allowed
Sorry, there was an error uploading your file.
```

I located the upload request and forwarded it to Burp Suite Repeater to experiment with different filename obfuscation techniques.

### Testing Multiple File Extensions

My first approach was to provide multiple file extensions. I changed the filename from:

```text
exploit.php
```

to:

```text
exploit.php.jpg
```

![](media/File_Upl5/img2.jpg)

Surprisingly, the application accepted the upload and indicated that the file had been uploaded successfully.

I refreshed the application to trigger a `GET` request for the uploaded file.

![](media/File_Upl5/img3.jpg)

However, the application displayed the contents of the PHP script as plain text instead of executing it. This suggested that the server was treating the file as an image or static content rather than executing it as PHP.

I returned to Repeater and tried another approach by adding a trailing dot to the filename:

```text
exploit.php.
```

The application rejected this attempt, returning the message that only JPG and PNG files were allowed.

Next, I attempted to URL-encode the dot in the filename:

```text
exploit%2ephp
```

This attempt was also rejected.

### Using a URL-Encoded Null Byte

My next approach was to use a URL-encoded null byte followed by an allowed image extension:

```http
filename="exploit.php%00.jpg"
```

The idea was that the application might interpret the filename differently during validation and file handling. In environments vulnerable to null-byte truncation, the validation logic may recognize the `.jpg` extension while a downstream component interprets the filename as ending at `.php`.

![](media/File_Upl5/img4.jpg)

As shown above, the application accepted the upload and indicated that the file had been saved as `exploit.php`.

I refreshed the application and inspected the request generated when it attempted to retrieve the uploaded file. I observed the following path:

```http
GET /files/avatars/exploit.php%00.jpg
```

The request returned a `404 Not Found` response.

![](media/File_Upl5/img5.jpg)

This made sense because the application had indicated that the uploaded file was saved as `exploit.php`, whereas the browser was still requesting the URL containing `%00.jpg`.

### Accessing the Uploaded PHP File

To access the file using the filename reported by the application, I forwarded the `GET` request to Burp Suite Repeater and removed the `%00.jpg` portion of the path.

The modified request targeted:

```http
GET /files/avatars/exploit.php
```

![](media/File_Upl5/img6.jpg)

This time, the server returned a `200 OK` response, and the response body contained the contents of `/home/carlos/secret`.

![](media/File_Upl5/img7.jpg)

I extracted the secret from the response and submitted it using the button provided in the lab banner.

The lab was successfully completed.

## Results

- Identified the application's file-extension validation mechanism.
- Tested multiple filename obfuscation techniques, including multiple extensions, trailing dots, and URL encoding.
- Successfully bypassed the upload restriction using a URL-encoded null byte.
- Uploaded the PHP web shell as `exploit.php`.
- Accessed the uploaded script directly and retrieved the contents of `/home/carlos/secret`.
- Successfully submitted the secret and completed the lab.

## Reflection

I initially tried using multiple extensions, but although the application accepted `exploit.php.jpg`, the server did not execute the PHP code. This showed me that getting a file past upload validation does not necessarily mean it will execute on the server.. lol

The successful approach involved using a URL-encoded null byte (`%00`) before an allowed image extension.And that also means there's thhe need to try different obfuscation methods when trying to bypass file upload restrictions.
