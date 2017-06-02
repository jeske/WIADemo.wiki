### WIADemo

### How to scan with a custom progress dialog?

[Item.Transfer method](https://msdn.microsoft.com/en-us/library/windows/desktop/ms630557(v=vs.85).aspx) allows transfer without progress, but no cancel and no way to get updated about progress.

Do I have to switch to twain?

### TWAIN 

* [Twain 2.4 specification](http://www.twain.org/specification/)
  * Page 4-21 explains "Execute the Transfer Using Buffers"

* [Twain dotnet](https://github.com/tmyroadctfig/twaindotnet) 
  * seems promising, at least it works and doesn't require C++ DSM DLL

* [Commercial: Dynamic .NET Twain](http://www.dynamsoft.com/Products/.Net-TWAIN-Scanner.aspx)

* [NTwain](https://www.nuget.org/packages/NTwain/) seems to also require DSM

* These two libraries work together, but they are huge, and semi broken:
  * [Twain Data Source Manager](https://github.com/twain/twain-dsm)
  * [Twain Csharp](https://github.com/twain/twain-cs) - cross platform (works on Mac and Linux!)




