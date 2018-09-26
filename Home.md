# ParsePDF Runbook & Flows

Within Outlook, simple mail rules trigger filtering

![](https://i.gyazo.com/2e064cc5ec459db6497aad6b0ad0e6f6.png)

The Flow watches the folder for emails identified as bills and then triggers the flow to detach PDF attachments, and create a blob with their contents. 

![](https://i.gyazo.com/e6a935bb4270a5494376081904f7f095.png)

The Flow triggers an Azure Automation Account job, which runs the ParsePDF-DEV Runbook using credentials stored in Runbook variables.

![](https://i.gyazo.com/fe80e69cdeb25a8fd9399ada113d1dc3.png)

The Runbook has two functions, one uses the iTextSharp Module (Imported into the Automation Account) to convert the PDF to text. The second function uses regular expression to identify the total cost of the bill. Date in addition to househould split is also being converted, and sent as JSON to a Flow HTTP endpoint

![](https://i.gyazo.com/ecc02c83ec02f71b527558c0aa4d297c.png)

The Flow then takes the JSON data, and can use it however it needs.

![](https://i.gyazo.com/282274facb3899c619f9d50bf0a8267f.png)

Excel, PowerBI, Email etc

![](https://i.gyazo.com/51b90ec91abfea0fe4be02dc082f4700.png)

The PowerShell Runbook is kept in sync with this repository's development branch through the automation account's source control in Azure. The original repository lives in GitLab

![](https://i.gyazo.com/c5ae9b418bb571ecdad2514183a70183.png)

