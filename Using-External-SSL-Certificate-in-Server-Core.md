Instructions on importing an origin certificate from CloudFlare.
1. Go to your CloudFlare dashboard and get the certificate and private key. Save them in files.
2. Use [OpenSSL](https://sourceforge.net/projects/openssl-for-windows/) to convert the files to a pfx file:
`openssl pkcs12 -export -out <your_new_file_name>.pfx -inkey <private_key_of_your_existing_certificate>.key -in <your_existing_certificate_file>.crt`
3. Update your appsettings.json or appconfig.json Kestrel server block:
```
"Kestrel": {
    "Endpoints": {
        "Https": {
            "Url": "http://127.0.0.1:5016"
            "Certificate": {
                "Path": "C:\\temp\\cloud.pfx",
                "Password": "123456"
            }
        }
    }
}
```