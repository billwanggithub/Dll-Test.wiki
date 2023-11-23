# Convert C code To Dll API and Call from C Sharp

***Test on Visual Studio 2019***

*by Bill Wang*

[**Download source code**](https://github.com/billwanggithub/Dll-Test.git):arrow_left:

## Instructions

### Create Dll From C Code

[**Download example**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/C%20Code%20to%20Dll):arrow_left:

#### **Install C++ DeskTop Workload**

![image](https://hackmd.io/_uploads/BJO4Cuh46.png)

#### **Create DLL Project**

![create dll project](https://hackmd.io/_uploads/Byl89WthNp.png)

#### **設定Compiler為C**

>***Project Property -> C/C++ -> Compile As -> Set compile as C Code(/TC)***
>
>***Project Property -> C/C++ -> Precompiled Header -> Not Using Precompiled Headers***

![Set compile as C Code](https://hackmd.io/_uploads/S1FbIF2Vp.png)

#### **Delete all generated \*c(pp), \*.h**

![delete uncessary files](https://hackmd.io/_uploads/B1UNMtnNa.png)

#### **Add  your C codes**

![image](https://hackmd.io/_uploads/Sk2kHFhVa.png)

#### **Modify header file for exporeted functions**

在要export出來的`variable/function`加上 `__declspec( dllexport )`

**Header File**

```clike=
#define DllExport   __declspec( dllexport )
struct MyData
{
/* Put data here. */
char* name;
unsigned age;
};

// export struct
DllExport struct MyData myData; 

//export function
DllExport int  func_add(int a, int b); 
DllExport int  func_sub(int a, int b);
```

**Source Code**

:warning: ***Must include the header file***

```clike=
#include "myfunction.h" //  Must include header
int func_add(int a, int b)
{
    return a + b;
}

int func_sub(int a, int b)
{
    return a - b;
}
```

#### 選擇Release/X64

![Configuration Mangaer as Release/X64](https://hackmd.io/_uploads/SJLHrth46.png)

#### **Compile完會看到產生的Dll檔**

![C](https://hackmd.io/_uploads/rkIVw924p.png)

![Compile Output](https://hackmd.io/_uploads/HyjwDqh4a.png)

#### **Use Dll Export Viewer to Verify if variables/function was exported**

[**Dll Export Viewer**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/Tool):arrow_left:

![dll viewer](https://hackmd.io/_uploads/ByXs82hVp.png)


### Use Dll in APP

[**Download example**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/Dll%20Client%20Test):arrow_left:

#### Creat Winform Project. Add the Dll you want to your project and Set ***Copy Always***

![image](https://hackmd.io/_uploads/BJkb69hEp.png)

#### Add the following code to import Function

***宣告Dll Function***

```csharp=
[DllImport("MyDll.dll", CharSet = CharSet.Auto, SetLastError = true)]
public static extern int func_add(int a, int b);
[DllImport("MyDll.dll", CharSet = CharSet.Auto, SetLastError = true)]
public static extern int func_sub(int a, int b);
```

***Use Imported Function***

```csharp=
sum = func_add(19, 5);
sub = func_sub(19, 5);
```

#### Compile as X64 & Run

![Run App](https://hackmd.io/_uploads/HyzfRqh4a.png)

## References

- [Export C functions for use in C or C++ language executables](https://learn.microsoft.com/en-us/cpp/build/exporting-c-functions-for-use-in-c-or-cpp-language-executables?view=msvc-170)
- [Walkthrough: Create and use your own Dynamic Link Library (C++)](https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-dynamic-link-library-cpp)
- [在 Visual Studio 2019 中建立和執行 C 專案](https://opensourcedoc.com/windows-programming/use-vs2019-for-c-projects/)
- [Using dllimport and dllexport in C++ Classes](https://msdn.microsoft.com/zh-tw/library/81h27t8c.aspx)
- [Determine Which Exporting Method to Use](https://msdn.microsoft.com/zh-tw/library/900axts6.aspx)
- [Win32 API: DLL - 2020
](http://www.bogotobogo.com/Win32API/Win32API_DLL.php)
