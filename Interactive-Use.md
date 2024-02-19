1. * Run WTF
1. * Enter Starting Folder and Search Mask
1. * If you want to process subdirectories (sub-folders), check the box
1. * Enter an output file. This can be something you manipulate at run-time in your scripts or you can produce an empty script (do nothing).
1. * (Optional) Enter (or browse) the name of a C# script file for On File processing.
1. * (Optional) Enter (or browse) the name of a C# script file for On Folder processing.
1. * Click the "Test Code" button to check the code for syntax errors. If no errors, process to the next step
1. * Click the "Process" button. 

Processing iterates through files and folders, calling your code for each. When it completes, an output file will be created. The output file contents are dictated by the user in their C# scripting code.
To output to the file during scripting, use the global StringBuilder object named OutputSB.

For example, to simply write the file name to the output, use:
`OutputSB.AppendLine(FileInfo.FullName);`

To write a folder name to output:
`OutputSB.AppendLine(FolderInfo.FullName);`
