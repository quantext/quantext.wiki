* ### How do I get my question and response data into Quantext?
Quantext accepts MS Excel files and takes advantage of multiple sheets to handle the responses to more than one question. You need to ensure your data is set out in the format specified in our [Data File Format Guide](https://www.quantext.org/static/files/Quantext%20Data%20File%20Format%20Guide%20v0.5.pdf)
* ### Is there a guide or documentation to get me started using Quantext?
Yes, here is our [basic guide](https://www.quantext.org/static/files/Quantext%20Quick%20Reference%20v0.5.pdf) and check the [Quantext Workbench](https://workbench.quantext.org/) for how-to screencasts, use cases and contributions from others using Quantext.
* ### How secure is data uploaded to Quantext? 
The demonstration Quantext site is secure and hosted by a cloud-based service (AWS). We take all care but no responsibility for your data. Use at your own risk. We do recommend that you anonymise any data prior to uploading to Quantext. If you choose to install Quantext on your own servers you should discuss data security with your own IT service provider. We hope to provide a hosted Quantext service later in 2018 and will provide an update on our policy regarding data security at that time.

* ## Why have my question numbers disappeared?
Question numbers in your Excel file can take pretty much any form and may include decimal points or other characters e.g. ii) or (5b) or 3.1.2. They can be text or number format. When displayed in the Quantext interface, questions appear as a simple numeric list, and the order reflects the order of questions in the original Excel file. Displaying the original question number format is on our to-do list.

* ## What if I have discussion forum data?
Quantext can handle basic discussion forum data. You need to add two columns to each Quantext responses sheet in your Excel file. In addition to the student id and response (or post), one additional column should contain an id number for the post and the second additional column should contain the parent post id (if the post is a response to a previous post). Do not use column headings. Each responses sheet in the file should reflect the discussion topic. Use the qIndex sheet to provide a topic index, in the same way that you provide a question index for standard questions and responses.

* ## Can I use Quantext to handle responses to survey questions?
Quantext is agnostic with respect to the content of your data file. As long as you can manage your data within the constraint of an index sheet (qIndex) with 2 columns (id and description), and subsequent sheets, named with ids specified in qIndex, Quantext can handle survey responses. Each named sheet should contain, at a minimum, an id column and a response column, 

* ## I've got funny characters in my data - how do I fix this?
Quantext encodes all uploaded data as UTF-8 (or unicode). If you upload a file encoded in a different format, (e.g. Latin-1 or ANSI), odd characters may appear in place of apostrophes, accents etc. This typically occurs when your LMS or other content or question system outputs files using character encodings that are not unicode encoded. Check to see if characters appear correctly when you import your question data to Excel. If they do not, you can fix this by saving as a tab delimited text file. Open the tab delimited file in a plain text editor, like TextEdit on the Mac or Notepad on Windows and save as unicode (utf-8). If you open the file again in Excel you should see apostrophes, macrons and other diacritical marks rendered correctly. Now, you can safely import the Excel file to Quantext.

* ## Why have my uploaded data files disappeared?
In order to apply updates to the demonstration version of Quantext, from time to time, we need to clear the database. If you find previously uploaded files have disappeared when you login you will need to upload files again. We recommend you note any settings used and in particular, where you have added categories, do save your analysis as an Excel file in case this occurs. We will always issue maintenance warnings before a database reset is required but to be on the safe side, save your work.

* ## Can I customise the Quantext report?
Not yet. We're seeking feedback from users about how they would use/are using the report and what the kinds of things they would like to be able to customise. If you have some ideas, do let us know!
 
* ## More than one person requires access to a Quantext Analysis 
We recommend setting up a separate GMail account for use with Quantext and share the username and password among those who need access to the files. In future, we plan to add permissions settings so that Quantext analysis can be easily shared, for example among members of a teaching team. Integration with institutional LMS is also on our [development roadmap](https://www.quantext.org/development).

* ## Who is using Quantext and what are they using it for?
Check our blog, [Quantext Workbench](https://workbench.quantext.org/) to see how other teachers and researchers are using Quantext. We welcome your experiences too - so check the [Contribute](https://workbench.quantext.org/contribute/) page for details on writing a blog post.
