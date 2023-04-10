# Getting Started with X11 for C#

Remember that you need to format in Program.cs
```
namespace YourNameSpace;

// TerraFX's Xlib
using TerraFX.Interop.Xlib;
using static TerraFX.Interop.Xlib.Xlib;

// DeafMan1983's ConvFunctions
using static DeafMan1983.ConvFunctions;

unsafe class X11Program
{
    // Here to write variables:

    int main(string[] args)
    {
        // Here to write logic, loop and oop-programming

        return 0;
    }

    // Do not change it! You should ignore it!
    // Because C# and C/C++ are not same. But C# it has static int Main() { ... }
    // For C/C++ has int main(int argc, char** argv) in C# and
    // it becomes int main(string[] args) { ... }
    static int Main(string[] args)
    {
        return new X11Program().main(args);
    }
}
```

Then you can develop own if you have learned about X11 in C# like TerraFX'S developer can help you or I have added any new tutorials for getting started steps...

Have Fun and happy coding your X11 App/WindowManager etc...