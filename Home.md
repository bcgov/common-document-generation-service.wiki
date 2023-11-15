## Common Document Generation Service (CDOGS)

The [Common Document Generation Service](https://cdogs.nrs.gov.bc.ca/) is an API for merging JSON data into xml-based templates powered by [carbone.io](https://carbone.io/).

### Resources

- [User Guide](User-Guide)
	- API structure
	- How to create templates
- [Hosted service](Hosted-Service)
	- Onboarding onto the hosted service
- [Deployment Guide](Deployment-Guide)
	- Customize your own CDOGS install to suit your needs
- [Architecture](Architecture)
	- A technical overview of CDOGS
- [Product Roadmap](Product-Roadmap)

### Contacts

CDOGS is developed by the [Common Services Team](https://bcgov.github.io/common-service-showcase/).  
Email: NR.CommonServiceShowcase@gov.bc.ca  
Community help: [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/nr-common-services-showcase)

***

CDOGS leverages [carbone.io](https://carbone.io/) for template generation and management, and uses [LibreOffice](https://www.libreoffice.org/) to perform PDF conversion. For more details, refer to the following:

- [Building a Carbone template](https://carbone.io/documentation.html#building-a-template)
- [Python-UNO LibreOffice wrapper](https://www.openoffice.org/udk/python/python-bridge.html)
