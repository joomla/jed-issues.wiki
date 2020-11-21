
# ARCHIVED - MOVED TO https://github.com/joomla-projects/jed-extensions-checker-ci - ARCHIVED - 


The following rules are the next planned iteration of the JED Checker.

[JED Checker](http://extensions.joomla.org/extension/jedchecker) is the current extension to control Joomla extensions. To revamp how the community and the JED directory to control and to manage the published extensions the following rules are going to be implemented in the upcoming JED Checker Service or [JED Extensions Checker CI](https://github.com/joomla/jed-issues/wiki/JED-Extensions-Checker-CI) service.

Until now the **JED Checker** extension has been a tool to audit and reject the practices not allowed on JED. The new service will be a tool to guide the extension developers on good Joomla practices. There are rules to control what is allowed on JED "JED Directory Requirements", but the are also rules about good practices that are not enforced on JED but they are desirable or nice to have (e.g Coding Standards).

Keep in mind these guidelines. JED Checker will provide:

- Education on the project practices and the general PHP quality recommendations
- Direction about what is recommended/required
- Example Sample code about how the issues can be solved

## JED Directory Requirements

- GL1 - General listing error
- LC1 - Licensing violation
- LC2 - Extension is Paid, but doesn’t include a link to a terms of service or license agreement
- LC3 - License link does not mention extensions
- LC4 - Invalid license type
- LK1 - Invalid project link
- LK2 - Invalid download link
- LK3 - Demo link points to a production site
- LK4 - Invalid documentation link
- LK5 - Invalid license link
- LK6 - Invalid support link
- MK1 - Unapproved marketing techniques
- PE1 - Internal processing error
- PH1 - Headers missing GPL license notice
- PH2 - Files missing JEXEC security
- PH3 - License tag missing or incorrect in the XML install file
- NM1 - Listing name does not match install name
- NM2 - Listing name does not follow naming conventions for extension-specific listings
- NM3 - Listing name contains “module” or “plugin”
- NM4 - Name/Title is a description
- NM5 - Version in name/title
- NM6 - Name already taken
- TM1 - Domain Violation
- TM2 - Extension Name Violation
- TM3 - Logo Usage Violation
- TM4 - Name/title contains a registered trademark
- TM5 - Improper fork
- SE2 - Extension does not install/uninstall on a basic setup
- SE3 - Extension is a hack
- SE4 - Extension modifies the permissions of files/folders without warning
- SY1 - Internal System Error
- XM1 - License tag missing or incorrect in XML install file(s)
- ZP1 - ZIP Archive Failure
- ER1 - Error Reporting Disabled
- US1 - Update Servers missing or incorrect in XML file(s).

For more information about the errors: https://extensions.joomla.org/support/knowledgebase/error-codes/submission-error-codes/

## Extension Structure

- Recommendations about Joomla API usage
- Discourage the use of inline script tags inside their body tags
- Discourage the use of addScript() or addStylesheet() instead of the HTML helper
- Discourage the use of addCustomTag to insert js or stylesheets in the head
- Promote the use of overrides
- Promote the use of deferred scripts or even put all the js before the closing
- Promote the use of assets included only on layouts (so they can be truly overridable)
- Discourage 3rd party extensions importing a custom version of a script shipped in core
- Don't allow $_POST or $_GET (I think this is already implemented...)
- Add static classic code analysis or other libraries for PHP Analysis

```
		// Leftover_folders
		$leftover_folders = array('DS_Store','svn','git');
		
		// Directdb
		$directdb = array('mysql_connect','mysql_query','mysql_close','mysql_​escape_​string','directdb');
		
		// Superglobals
		$superglobals = array('$_GET','$_POST','$_SESSION','$_COOKIE','$_FILES');

		// Notice groups
		$notice_groups = array('errorlog','todo','error_log','var_export','var_dump','@TODO');

		// The following strings will have this syntax: 'JUtility::checkToken' or 'JWebClient'
		$compatibility_groups_not_object_operator = array('JFTP','JLDAP','JWebClient','JloadResultArray','nameQuote','JParameter','JElement','JFormFieldEditors','JHtmlImage','JRules','JSimpleXML','JPane','JRequest','assignRef','JError','isWinOS','checkToken','toMysql','sendMail','sendAdminMail','getToken','getXMLParser','mootools');
		
		// The following strings will have this syntax: '$db->getEscaped'
		$compatibility_groups_object_operator = array('getEscaped');
```

- jQuery 1.x (DEPRECATED) and 2.x
- Don't allow 3rd party extensions to import a custom version of jquery
- Namespaces

## Common Errors

## Compatibility

PHP stable, PHP 7.2 or superior

[Potential backward compatibility issues in Joomla 4](https://docs.joomla.org/Potential_backward_compatibility_issues_in_Joomla_4)

## Mobile Optimizations

PageSpeed API / Lighthouse on an external demo site?

## Translations

- English translation
- Points for each translation

## Licenses

- Allow any OSI-approved license: Open Source Licenses https://opensource.org/licenses

## Security

## Coding Standards - Nice to Have

- Joomla Standard
- PSR-2

 

 
 
 
 