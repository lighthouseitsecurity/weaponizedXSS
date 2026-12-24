# Joomla

Joomla [1] is a free and open-source CMS, written in PHP.

As of 2026 [2, 3], Joomla:
* holds a **1.6% market share** for CMS-powered websites (1.1% of all websites)
* is used by over **870,000 websites**

## Test Environment

### Installed Software

* Joomla 6.2.2
* PHP 8.5.4
* MariaDB 11.8.6
* Apache 2.4.66
* Ubuntu 26.04.1 LTS
* **NOTE**: all default installations

### Vulnerable Page (`rxss.php`)

```
<?php echo '<div>' . $_GET['q'] . '</div>'; ?>
```

## Overview

### Authenticated XSS (administrative privileges)

* Create New Admin User (ATO)
* Install Module (RCE)
* Patch File (RCE) - template `error.php`

### Unauthenticated XSS

* iframe Login Page (Phish)

## References

[1] [https://www.joomla.org/](https://www.joomla.org/)

[2] [https://w3techs.com/technologies/details/cm-joomla](https://w3techs.com/technologies/details/cm-joomla)

[3] [https://whatcms.org/c/Joomla](https://whatcms.org/c/Joomla)
