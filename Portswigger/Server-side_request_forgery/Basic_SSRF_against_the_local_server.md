# Basic SSRF Against the Local Server

## Objectives

To solve the lab, modify the stock check URL to access the internal admin interface at `http://localhost/admin` and delete the user `carlos`.

## Background

This lab contains a stock check feature that fetches information from an internal system.

The vulnerability occurs because the application allows users to control the URL used by the server to make HTTP requests. By manipulating this URL, it is possible to make the server send requests to internal resources that would otherwise be inaccessible externally.

This is an example of **Server-Side Request Forgery (SSRF)**.

## Tools Used

- Burp Suite
- Chrome

## Methodology

I started by accessing the application, opening a product, and using the **Check stock** option beneath the product details.

![](images/img1.png)

I then inspected the resulting HTTP request in Burp Suite.

![](images/img2.png)

The request contained a `stockApi` parameter with the following URL, URL-encoded:

```text
stockApi=http%3A%2F%2Fstock.weliketoshop.net%3A8080%2Fproduct%2Fstock%2Fcheck%3FproductId%3D3%26storeId%3D3
```

This indicated that the application was making a server-side request to retrieve stock information from an external stock management service.

I forwarded the request to Burp Suite Repeater to investigate whether I could manipulate the destination URL.

### Accessing the Internal Admin Interface

I replaced the original `stockApi` value with:

```text
stockApi=http%3a//localhost/admin
```

The application returned a `200 OK` response containing the internal admin interface.

![](images/img3.png)

The admin interface displayed functionality for deleting users. I initially attempted to open the response in the browser and delete the user `carlos` directly.

However, the application returned the following message:

```text
Admin interface only available if logged in as an administrator, or if requested from loopback
```

![](images/img4.png)

The admin interface enforced an additional restriction. Access was permitted either to an authenticated administrator or to requests originating from the loopback interface.

### Constructing the Internal Deletion Request

Since the request was being made through the vulnerable stock check functionality, I examined the response returned when I accessed the admin interface through the manipulated `stockApi` parameter.

From the response, I identified the endpoint responsible for deleting users:

```text
/admin/delete?username=carlos
```

This gave me the exact path and parameter needed to perform the deletion.

![](images/img5.png)

I then modified the `stockApi` parameter to point directly to the deletion endpoint on the local server:

```text
stockApi=http://localhost/admin/delete?username=carlos
```

![](images/img6.png)

After submitting the modified request, the application returned a `302` redirect response.

I followed the redirect and observed that the lab had been successfully completed.

The important part of the exploitation was constructing the internal URL to target the deletion endpoint directly, rather than simply accessing the admin interface.

## Results

- Identified that the stock check functionality made server-side HTTP requests using a user-controlled URL.
- Successfully manipulated the `stockApi` parameter to access the internal admin interface through `localhost`.
- Identified the internal endpoint responsible for deleting users.
- Constructed a request to `/admin/delete?username=carlos`.
- Successfully deleted Carlos and completed the lab.

## Reflection

This lab introduced me to Server-Side Request Forgery (SSRF) and demonstrated how a feature that retrieves information from an external service can become an entry point for accessing internal resources.

One important observation was that the application did not simply display the admin interface; it also exposed an internal endpoint that could be accessed through the same vulnerable functionality. By inspecting the response and understanding the application's request flow, I was able to identify the exact endpoint needed to complete the attack.

Also. accessing an internal resource does not necessarily mean every action within that resource will succeed. The admin interface had an additional restriction, but because the request originated from the local server, I could target the deletion endpoint directly through the vulnerable stock check feature.

On to the next!