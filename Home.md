#Creating Donor Year statements from Quickbooks Non-Profit

Quickbooks does not do a complete job of creating donor statements.  There are some solutions you can buy out on the web.  I decided to write a program to create statements this year.  You start by creating a sales report in Quickbooks and saving it as a CSV file.  You also create a MS Word template file that is used to create the letter for each donor.  An example is included as a starting point for you.  You need to edit the template by entering your return address, and signature.  You can also add your logo.  The program does the rest.  More information is available in the PDF that is included with the release
> [Latest Release](https://github.com/ASM-SW/DonorStatement/releases/latest)

I originally wrote this for the year end statement.  I have already used it to send out a thank you letter for a special fund raising event.

##System Requirements   
Before running the program, you need to install Microsoft .Net Framework 4.6.  There is a good chance that this is already installed on your PC.  If it isn’t installed the program won’t run and will give you an error message that won't tell you what the real problem is.  You can download and install .NET form Microsoft:
https://www.microsoft.com/en-us/download/details.aspx?id=49981

## Tested Configuration
I tested it with a CSV report generated form Quickbooks 2016 and Word 2016.  The documentation on the Microsoft website leads me to believe that it should work with Word 2013 and later.  Word must be installed on your local computer.  Any CSV report with the correct column headings can be used.
   
##Notes on Install
The installation files have not been signed.  I am working on fixing that.  In the meantime, Windows puts up a nasty message.  In Windows 10 it says "Windows Protected your PC".  Click on "More Info".

The next page says "Publisher Unknown".  This is because I have not gone through the process to get a certificate.  Click on "Run anyway".  This will install the program.  Note:  Your anti-virus program may also complain because this isn't a well-known program.  Click on a button that says something like "Run Anyway".  You may then get another message from windows asking permission to install the program.  Click Yes.
