The following has been referenced from a [Medium](https://medium.com/swlh/register-an-external-domain-with-aws-api-gateway-using-an-aws-certificate-414a1568d162) article.

# Setup

## Certificate DNS Validation
During `PsTeamsServiceStack` deployment, the `PsTeamsServiceCert` certificate requires DNS validation. The stack will not finish deploying until the validation is completed.

1. Find the associated certificate resource in the console under AWS Certificate Manager. Note down the CNAME name and CNAME value associated with your domain.
2. In NameCheap under "Host Records", add a new CNAME record. The host should correspond with the CNAME name and the value should correspond with the CNAME value. You may need to remove the domain appended to the end of the CNAME name (eg. `_1234.statsugiri.gg` should become `_1234`). Certain browsers (eg. Chrome) may crash when trying to copy-paste ([for example](https://twitter.com/sweetastandy/status/1441117620489515023?lang=en)). Safari has been confirmed to work without crashing.
3. Check if the certificate status registers as "Issued". This may take up to 30 minutes.
4. Add the "Target Domain Name" as a CNAME with the host as your subdomain to NameCheap.

## Route53 Redirection with NameCheap
Following deployment, go to "Custom domain names" in the API Gateway console. Note the API Gateway domain name under the domain. Create a new CName record with your subdomain as host and aforementioned domain name as the value. DNS propagation may take up to 30 minutes.

# Takedown

1. Remove the CName records from your domain in the NameCheap console.
2. Verify your certificate has been deleted. If the console provides an error about Cloudfront resources in use, please wait up to 20 minutes for the certificate to disassociate from the resource.