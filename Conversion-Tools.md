Through attempting to find different tools to use in order to convert the VB.Net Codebase to C#, I Found there is no perfect Converter that includes adding correct file references to the code required for C# to operate. Various free online converters would work with some cases, yet completely fail with others, making the whole converter for our requirements redundant. 

### Tools able to use
http://converter.telerik.com/ - Online Converter, can only convert single file at a time

https://www.carlosag.net/tools/codetranslator/ - Online Converter, can only convert single file at a time

https://www.developerfusion.com/tools/convert/csharp-to-vb/ - Online Converter, Able to do batch conversion

ConvertNet2 – available from https://marketplace.visualstudio.com/items?itemName=fishcodelib.ConvertNETBasedonNET45 Trial version has a batch converter with limited number of uses

Econnetvert – available from https://archive.codeplex.com/?p=econnetvert 

### Summary
The best converter from what I found was called “ConvertNet2” Which allowed me to convert the VB.Net to C# with no errors in the process. The only problem is the referencing, I will need to manually go through each code file and add in the correct referencing to various sauces that didn’t get added, such as simple things like “using SwinGameSDK” or “using System”. Along with having to add in necessary file references to allow for different sets of code to communicate to one another without getting error messages like “the resource does not exist in the current context.
