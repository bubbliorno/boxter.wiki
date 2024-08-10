Currently, the website is being hosted through **GitHub Pages**. I might move it to another service like Cloudflare or Google. Though, for now, this is fine.

I bought the domain **boxter.fun** through a domain name registrar. Here, I was able to link the website to the custom domain name. I had to learn about DNS records to do this:
* A & AAAA records
* CNAMEs
* SRVs
* CAAs

## Difficulties
DNS records were a lot of information and I struggled to fully understand how to use them. I spent a lot of time figuring out how to redirect my domain and subdomain (www) to the correct IP addresses.

I did eventually figure out how to configure them correctly. This allowed me to access my website through the domain, as well as be eligible to enforce HTTPS for the site.