These are the checklists and procedures used by the JED team.

_Follow these procedures strictly. If you have any suggestion, please contact the Team Manager or the Assistant Team Manager._

## New Extensions Review

1. Access Content / Extensions
2. Filter Published = Published
3. Filter Approved = Pending (don't ask why)
4. Sort by Date added desc
5. Copy-paste the list of extension names to process

## Extensions Review

1. Search for the extension name (If it doesn't there, click on *Clear filters* ... don't ask why)
2. Download the extension
3. Check the extension with the [JED Checker](https://extensions.joomla.org/extension/jedchecker/)

### Analysis of JED Checker Output

1. If there are errors, they must be reported to the user
2. Exception: "Rule encoding - Base64 or other types of encoding in the files" warnings on Controllers, OK. Otherwise, check the code.
3. Exception: "Rule PH2", warnings on 3rd party Libraries are OK

### Extension Name Review

The extension name must comply the [JED Naming Conventions](http://extensions.joomla.org/support/knowledgebase/item/extension-names).

Most common naming errors:

1. **Install name of your extension doesn't match**. *We must manually check the name in the XML manifest.*
2. **plugin name**. “{Type} - {Extension Name}”
3. **Reserved words**. the extension name includes the reserved words "plugin2, "module" or "mod_".
4. **Use of Joomla**. “{Extension Name} for Joomla”
5. **extension specific names - Parent - Naming Conversion**. “{Extension Name} for {Parent Extension}”

### Final Check Up

1. **Download Link**. It must go directly to the extension (No list of extensions or home page of the site. Required Login is OK).
2. **Extension Description**. Does it sound right? Rings any bell... in case of any doubt, just in case ask another team member.
3. **Paid Extensions**. Check the license. GPL? Or, a modified version? Does it sound right? Rings any bell...

### Communicate the result

1. Extension / Email
2. Pending / Approved
3. Pending / Waiting for response and Reason
3. Pending / Reject (Severe Errors or Misconduct)


