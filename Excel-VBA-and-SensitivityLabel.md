Recently my company adopted a sensitivity labeling schema for files stored on shared drives. It makes sense, but Microsoft's implementation has little to no documentation out there, and it broke the export process of an Access database I created and maintain.

The short version is that my database stores runbooks -- records that tell operations about what our nightly batch jobs do, what commands they invoke, and who to contact when they break. These runbooks change pretty frequently as new jobs get added, old jobs are retired, people come and go, etc., so there's a data-validating Excel form for every runbook that users can download and update then submit for approval and import. The VBA for generating those runbook templates broke recently, and all indications pointed to Excel prompting for a Sensitivity Label before allowing the file to be saved.

In order to eliminate the prompt, VBA needs to provide the label information before Save is invoked.  Unfortunately the .LabelId information required isn't readily available without some digging.  
1. The easiest thing to do is open a document that is already saved and labeled appropriately, or create one manually and save it with the desired sensitivity label.
2. Next, switch to the Developer tab and open Visual Basic. Ensure the Immediate window is open with Ctrl-G or View > Immediate Window.
3. Type in `?Application.ActiveWorkbook.SensitivityLabel.GetLabel` and press Enter.  It will spit out a 36-character string. This is your LabelId.

Now you need to modify your code to create the label info for your new files:
```
Dim myLabelInfo as Office.LabelInfo
...
Set myLabelInfo = Application.ActiveWorkbook.SensitivityLabel.CreateLabelInfo()
With myLabelInfo
  .AssignmentMethod = MsoAssignmentMethod.STANDARD
  .Justification = "Some justification needed only if downgrading label."
  .LabelId = "<insert your 36-char string here>"
  .LabelName = "<text of label>"
End With
...
```
And invoke your save function.
The LabelName, in my case, was either "Non-Sensitive" or "Company Confidential Information" or a few others, but you get the idea. Justification appears to be free-form text with no real format or value, but it's a required field according to Microsoft's docs.

Hope that helps!