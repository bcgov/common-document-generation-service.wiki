## Common Document Generation Service (CDOGS)

The [Common Document Generation Service](https://cdogs.nrs.gov.bc.ca/) is an API for merging JSON data into xml-based templates powered by [carbone.io](https://carbone.io/).

### Resources

- [Quick Start](Quick-Start)
	- A quick how-to on using CDOGS
- [Hosted service](Hosted-Service)
	- Onboarding onto the hosted service
- [Deployment Guide](Deployment-Guide)
	- Customize your own CDOGS install to suit your needs
- [Hosted vs. self-hosted](Hosted-vs-Self-hosted)
	- Should I use the hosted service, or run my own instance of CDOGS?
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
