### Requirements

Sentry Two-Factor Authentication will work with the following versions of Magento:

* Magento Community 1.6, 1.7, 1.8, 1.9
* Magento Enterprise 1.14, 1.13, 1.12, 1.11


### Installation

You can download the extension from this website. Once downloaded, install it on your Magento site with the *Direct File Upload* option in your system's Magento Connect Manager. It is recommended to disable the Magento compiler before installation. Should you wish to use modman, a modman configuration file is included.

**Attention:** If you see a 404 error when trying to access the Sentry administrator control panel, try logging out and then back into your administrator account.

### Configuration

Following installation, any required server-side configuration is performed from the Magento administrator's control panel by selecting *System > Configuration > Sentry > Two-Factor Auth Settings*

Using this panel, you can select either Google Authenticator or Duo Security as your preferred authentication provider or disable two-factor authentication. If you wish to use Duo Security, you must first create a Duo Security account and create a new integration for your Magento website. More information is available on the [Duo Security website](https://www.duosecurity.com/docs/getting_started).

**Attention:** Due to the system architecture of Magento, the Magento Connect Downloader is not protected by this extension. It is *critically* important to protect the downloader from unauthorized access as it is a common target for attack. For this reason, we strongly recommend restricting the /downloader directory access to only a few trusted IP addresses. Implementation will vary by web host and it is recommended that you contact your web host's technical support staff for assistance.