# Using a Self Signed Certificate
1. Open PowerShell as Administrator
1. Run `$cert = New-SelfSignedCertificate -CertStoreLocation cert:\localmachine\my -DnsName <your-dns-name> -NotAfter (Get-Date).AddYears(25)` to create the certificate and add it to your local certificate store. Additional DNS names can be added using commas as delimiters. You can view it by clicking "Start" and opening "Manage Computer Certificates". It will be listed under Certificates - Local Computer > Personal > Certificates.
1. Export your new certificate by running `Export-PfxCertificate -cert ('cert:\localmachine\my\' + $cert.Thumbprint) -FilePath "C:\ABC Software\ABC Server Core 16\cert.pfx" -Password (ConvertTo-SecureString '<your-password>' -Force -AsPlainText)`. You may skip the `-Password...` portion if you prefer.
1. Add/Update your appconfig.json Kestrel server block.
1. Copy the cert.pfx to each client machine and double click it to import it into User (or local machine) > Trusted Root Certification Authorities.

# Using Origin Certificate from CloudFlare.
1. Go to your CloudFlare dashboard and get the certificate and private key text blocks and save them into `.key` and `.crt` files.
1. Use [OpenSSL](https://sourceforge.net/projects/openssl-for-windows/) to convert the files to a pfx file:
`openssl pkcs12 -export -out <your_new_file_name>.pfx -inkey <private_key_of_your_existing_certificate>.key -in <your_existing_certificate_file>.crt`
1. Add/Update your appconfig.json Kestrel server block.

# appconfig.json
```
"Kestrel": {
    "Endpoints": {
        "Https": {
            "Url": "https://<your-dns-name>"
            "Certificate": {
                "Path": "C:\\ABC Software\\ABC Server Core 16\\cert.pfx",
                "Password": "<the password you specified>"
            }
        }
    }
}
```