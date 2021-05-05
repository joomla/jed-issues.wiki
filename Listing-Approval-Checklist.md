## Extension Review Checklist

> Procedure: New Extensions Review
> 
> 1. Access Content / Extensions
> 2. Filter Published = Published
> 3. Filter Approved = Pending (don't ask why)
> 4. Sort by Date added desc
> 5. Copy-paste the list of extension names to process
> 6. Search for the extension name (If it doesn't there, click on *Clear filters* ... don't ask why)
> 7. Visit the extension and follow the checklist

In the Info Tab:

1. Check that the title _doesn't include any words that are not permitted_. Examples include:

- Joomla (only permitted in the form “{Extension Name} for Joomla”, unless Open Source Matters have granted explicit permission via the Joomla! Trademark & Licensing Working Group)
- Component
- Module (or mod_)
- Plugin
- Extension
- Free
- Language strings
- Version numbers
- Offensive words
- A title that is more like a description than a title
- Registered Third-Party Trademarks

2. If the listing is for an extension-specific extension, check that the name is in the form “{Extension Name} for {Parent Extension}” (if not, the error code is NM2)

* [Extension Naming Issues Reply Templates](https://github.com/joomla/jed-issues/wiki/Extension-&-Ticket-Reply-Templates#extension-naming-issues)

> Most common errors:
>
> 3. **Reserved words**. the extension name includes the reserved words "plugin2, "module" or "mod_".
> 4. **Use of Joomla**. “{Extension Name} for Joomla”
> 5. **extension specific names - Parent - Naming Conversion**. “{Extension Name} for {Parent Extension}”

### Check that the download link goes directly to the download

- Check that the download link goes directly to the download or a page on the developer’s website with the download or add to cart button (it should not link to a list of extensions)
- Select the ‘Requires Registration to Download’ option if the extension is listed as free and the download cannot be started without registering an account
- Check that there is no other buttons or links before the link to download/purchase.

## Check that an appropriate category has been selected

## Content Checklist

In the Content Tab:

Check for anything that is not permitted in descriptions, such as:

* Offensive words
* Bribery
* Rewards in exchange for reviews
* Promoting a Pro version of the extension

## Pricing Checklist

In the Pricing Tab:

Check that both of the Download Type boxes are the same (i.e. both free, or both paid)

If the extension is listed as Free:

* Check that the developer’s website doesn’t have any ‘Pricing’ or ‘Subscription’ pages (often found with chat extensions). If an extension requires payment to function, it must be listed as Paid.
- A ‘tweet to download’ button or similar is classified as a payment
- Check that if it is an online service, it has at least a free tier. Free trials are considered Paid extensions.

If the extension is listed as Paid:

* Check that the Documentation, Support and License links have been filled in on the Info Tab (if not, this is error code LC2)

## JED Checker Review

It’s recommended to use the latest version of the JED Checker in a test environment. You can download the latest release of JED Checker here: http://extensions.joomla.org/extension/jedchecker 

Download the extension using the blue Download button at the bottom of the Info Tab

1. Run the downloaded file through the JED checker
2. If all sections come back as green, yellow or blue, then the file has passed the tests.
3. If any sections come back as red, then the file has failed. (note that third-party library files do not need to comply with the JED rules, apart from their licensing)

### Known Exceptions

1. "Rule encoding - Base64 or other types of encoding in the files" warnings on Controllers, OK. Otherwise, check the code.
2. "Rule PH2", warnings on 3rd party Libraries are OK. Take into account that sometimes extensions include 3rd party libraries (err code PH2); these cases are false positives and do not have an obligation to have J_EXEC.

## Extension Manifest Manual Checkup

* Check that the install name matches the listing name exactly (you will need to find the XML file or en-GB in the file to find the value of any language strings)
* A plugin install name must have the form: “{Type} - {Extension Name}”
* An extension-specific extension install name should have the form: “{Extension Name} for {Parent Extension}”

> Most common errors:
>
> 1. **Install name of your extension doesn't match**. *We must manually check the name in the XML manifest.*
> 2. **plugin name**. “{Type} - {Extension Name}”

* [Extension Naming Issues Reply Templates](https://github.com/joomla/jed-issues/wiki/Extension-&-Ticket-Reply-Templates#extension-naming-issues)

If any issues are found, notify the developer of them by sending a message via the Email Tab. If possible, use one of the template replies: https://github.com/joomla/jed-issues/wiki/Extension-&-Ticket-Reply-Templates

Otherwise, publish the extension!
