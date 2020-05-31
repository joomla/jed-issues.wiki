This is the first draft of a Joomla 4 FAQ for extensions developers.

**A huge Thank You to our volunteers!** This is the current **Joomla 4 Beta**: https://github.com/joomla/joomla-cms/releases/tag/4.0.0-beta

## Main Questions

### Which are the Potential backward compatibility issues in Joomla 4?

This is the official reference of Potential backward compatibility issues in Joomla 4: https://docs.joomla.org/Potential_backward_compatibility_issues_in_Joomla_4

On top of the Potential backward compatibility issues, **the biggest change** is the new templates based on Bootstrap 4 and other modern front-end tools.

### What is Joomla 3.10 compatibility layer?

Joomla 3.10 and Joomla 4 will come with a compatibility layer to easy the transition to Joomla 4. The compatibility layer will be removed on Joomla 5.

For instance, the J-Classes are aliases to the new namespaced classes. `JRegistry` => `\Joomla\Registry\Registry`.

### What is the Joomla 3.10 and the Update Checker?

The **Update Checker** is an extension that will be included on Joomla 3.10 to confirm if the hosting and the installed extensions (update.xml) are compatible with Joomla 4. 

The checker will verify the configuration of the hosting and the availability of the J4-compatible versions of the installed extensions.

For more information: https://magazine.joomla.org/all-issues/may-2020/joomla-3-10-and-the-update-checker

### Does Joomla 4 have a compatibility layer for Bootstrap 2.3?

No. All extensions must drop the use of Bootstrap 2.3 in the migration to Joomla 4.

## About PHP Namespaces

### Is the namespacing of extensions mandatory or recommended on Joomla 4?

It is recommended. The use of namespaces will be mandatory for Joomla 5.

### Can an extension without namespaces run on Joomla 4?

Yes

## About the Front-end development

### Are extensions encouraged to be Framework Agnostic?

That would be ideal but supporting the core backend template and core frontend template should be a good start. As for the frontend, it would be similar to now.

### Is it defined that Joomla 5 will come with Bootstrap 5?

No. There are no plans about the Framework to be used in Joomla 5 yet.



### What is Joomla 4.0 CSP's?

?

### How to securely use the Joomla secret

?

### Is there a new recommended extension directory organization?

Yes, this is the new extension organization:

- forms
- helpers
- src
    - Controller
    - Dispatcher
    - Helper
    - Model
    - Service
    - View
- tmpl

### Is there a new priority of view overrides?

Reference: https://docs.joomla.org/Understanding_Output_Overrides

?

### What are the services and providers in Joomla 4?

?

### Can an extension follow the Joomla 3 extension organization? 

Yes

### Is mandatory the use of namespaces in Joomla 4?

No

### Is Joomla 4 organized by PSR4 autoloading?

Ref: [PSR-4: Autoloader](https://www.php-fig.org/psr/psr-4/)

The CMS now follows the PSR-4 definitions.

### Does Joomla 4 have Container?

?

### Does Joomla 4 have Dependency Injection?

?

### Do `jimport` and `JLoader` work in Joomla 4?

Yes

### Can we use still use the current J classes and J helpers in Joomla 4? For instance, JText

Yes. Please, take into account that they will be removed on Joomla 5.

### What are the official reference extensions for Joomla 4?

- [Weblinks for Joomla 4](https://github.com/joomla-extensions/weblinks/tree/4.0-dev)
- [Patchtester for Joomla 4](https://github.com/joomla-extensions/patchtester)

### What is going to be deprecated in Joomla 5? 

Please, check the list of classes that will be deprecated in `libraries/classmap.php`.

### About the front-end development, what have changed? jQuery? Bootstrap?

?

### How does the core team build the front-end files? What has changed?

?

### What autoloaders are active in Joomla 4?

?


