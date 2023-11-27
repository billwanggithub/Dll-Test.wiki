# Convert C code To Dll API and Call from C Sharp

***Test on Visual Studio 2019***

*by Bill Wang*

:::spoiler
[TOC]
:::

[**Download source code**](https://github.com/billwanggithub/Dll-Test.git):arrow_left:

## Instructions

### Export C Code to Dll

[**Download example**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/C%20Code%20to%20Dll):arrow_left:

# Convert C code To Dll API and Call from C Sharp

***Test on Visual Studio 2019***

*by Bill Wang*

***Table of Content***
<details>
[TOC]
</details>

[**Download source code**](https://github.com/billwanggithub/Dll-Test.git):arrow_left:

## Instructions

### Export C Code to Dll

[**Download example**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/C%20Code%20to%20Dll):arrow_left:

<details>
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
    
typedef struct SimpleStruct SimpleStruct;
struct SimpleStruct
{
    int money;
    int age;
};

//export function
DllExport int  func_add(int a, int b); 
DllExport int  func_sub(int a, int b);
```

**Source Code**

:warning: ***Must include the header file***

```clike=
#include <stdio.h>  
#include <string.h> 
#include "myfunction.h" //  Must to include header
int func_add(int a, int b)
{
    return a + b;
}

int func_sub(int a, int b)
{
    return a - b;
}

int func_simple_struct(SimpleStruct *myData)
{
    // Your function implementation here
    myData->age = 100;
    myData->money = 200;
    return myData->age + myData->money;
}
```

#### 選擇Release/X64

![Configuration Mangaer as Release/X64](https://hackmd.io/_uploads/SJLHrth46.png)

#### **Compile完會看到產生的Dll檔**

![C](https://hackmd.io/_uploads/rkIVw924p.png)

![Compile Output](https://hackmd.io/_uploads/HyjwDqh4a.png)

#### **Use Dll Export Viewer to Verify if variables/function was exported**

[**Dll Export Viewer**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/Tool):arrow_left:

![verify dll](https://hackmd.io/_uploads/HJfip3hVp.png)
 </details>


### Import C Code Dll in C Sharp

[**Download example**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/Dll%20Client%20Test):arrow_left:

<details>
#### Creat Winform Project. Add the Dll you want to your project and Set ***Copy Always***

![image](https://hackmd.io/_uploads/BJkb69hEp.png)

#### Add the following code to import Function

***宣告Dll Function***

```csharp=
//宣告成struct, not Class
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct SimpleStruct
{
    public int money; // int : 4 bytes
    public int age;
}

const string DllPath = "MyDll.dll";
[DllImport(DllPath, CallingConvention = CallingConvention.Cdecl)]
public static extern int func_add(int a, int b);
[DllImport(DllPath, CallingConvention = CallingConvention.Cdecl)]
public static extern int func_sub(int a, int b);
```

***Use Imported Function***

```csharp=
// Test simple functions
int sum = 0;
int sub = 0;
sum = func_add(19, 5);
sub = func_sub(19, 5);

// Test SimpleStruct
SimpleStruct data = new SimpleStruct
{
    money = 10,
    age = 25
};

// 觀察 data 內容是否被改
int result = func_simple_struct(ref data);
```

#### Compile as X64 & Run

![Run App](https://hackmd.io/_uploads/HyzfRqh4a.png)
</detail>

### References

- [Export C functions for use in C or C++ language executables](https://learn.microsoft.com/en-us/cpp/build/exporting-c-functions-for-use-in-c-or-cpp-language-executables?view=msvc-170)
- [Walkthrough: Create and use your own Dynamic Link Library (C++)](https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-dynamic-link-library-cpp)
- [Passing Structures](https://learn.microsoft.com/en-us/dotnet/framework/interop/passing-structures?redirectedfrom=MSDN)
- [在 Visual Studio 2019 中建立和執行 C 專案](https://opensourcedoc.com/windows-programming/use-vs2019-for-c-projects/)
- [Using dllimport and dllexport in C++ Classes](https://msdn.microsoft.com/zh-tw/library/81h27t8c.aspx)
- [Determine Which Exporting Method to Use](https://msdn.microsoft.com/zh-tw/library/900axts6.aspx)
- [Win32 API: DLL - 2020
](http://www.bogotobogo.com/Win32API/Win32API_DLL.php)

## Using struct pointer

| C                    | C#                      |
| -------------------- | ----------------------- |
| SimpleStruct *myData | ref SimpleStruct myData |

***C Code***
Header File

```clike=
/* Header File*/
typedef struct SimpleStruct SimpleStruct;
struct SimpleStruct
{
int money;
int age;
};

DllExport int func_simple_struct(SimpleStruct* myData);
```

Code

```clike=
/* C code*/
int func_simple_struct(SimpleStruct *myData)
{
// Your function implementation here
myData->age = 100;
myData->money = 200;
return 9999;
}
```

***C Sharp***

```csharp=
//宣告引用dll function, 使用ref for pointer
[DllImport(DllPath, CallingConvention = CallingConvention.Cdecl)]
public static extern int func_simple_struct(ref SimpleStruct myData);

//宣告成struct, not Class
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct SimpleStruct
{
    public int money; // int : 4 bytes
    public int age;
}

// Test SimpleStruct
SimpleStruct data = new SimpleStruct
{
    money = 10,
    age = 25
};

// 觀察 data 內容是否被改
int result = func_simple_struct(ref data);
```

## Using struct(pointer inside) pointer

*Struct*
| C | C#  |
|-|-|
| char *name; | \[MarshalAs(UnmanagedType.LPStr)\]   public   string name;  |

*Function*
| C/C++                                                                              | C#                                                                                |     |     |     |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --- | --- | --- |
| pointer                                                                            | ref                                                                               |     |     |     |
| StructWithPointer* func_struct_pointer(StructWithPointer* data1, char* lastName) | IntPtr   func\_struct\_pointer(ref   StructWithPointer data1,   string lastName); |     |     |     |

:::info
C#
- 取得pointer
`IntPtr resultPtr =   func_struct_pointer(ref dataWithPointer1,   "Wang");`
- pointer對應到`struct`
`StructWithPointer dataWithPointer2 = Marshal.PtrToStructure<StructWithPointer>(resultPtr);`

:::

***C Code***
Header file

```clike=
typedef struct StructWithPointer StructWithPointer;
struct StructWithPointer
{
    char *name;
    int age;
};

DllExport StructWithPointer* func_struct_pointer(StructWithPointer* data1, char* lastName);
```

Code

```clike=
StructWithPointer* func_struct_pointer(StructWithPointer* data1, char* lastName)
{
    
    StructWithPointer* data2 = (StructWithPointer*)malloc(sizeof(StructWithPointer));

    // Check if the allocation was successful
    if (data2 != NULL)
    {
        // Copy the values from data1 to data2
        data2->age = data1->age + 10;
        // Assign data1->name to data2->name
        data2->name = "Bill Wang";

        // Return the pointer to the allocated memory
        return data2;
    }
    else
    {
        // Handle the case where memory allocation failed
        // For example, you might return NULL or take appropriate action
        return NULL;
    }
}
```

***C Sharp***

```csharp=
[StructLayout(LayoutKind.Sequential, CharSet = CharSet.Unicode, Pack = 1)]
public struct StructWithPointer
{
    [MarshalAs(UnmanagedType.LPStr)]
    public string name;  // Marshaled as LPStr (null-terminated ANSI string)

    public int age;
}

[DllImport(DllPath, CallingConvention = CallingConvention.Cdecl)]
public static extern IntPtr func_struct_pointer(ref StructWithPointer data1, string lastName);

// Test func_struct_pointer
StructWithPointer dataWithPointer1 = new StructWithPointer
{
    name = "Bill", // pointer: 64 bit address
    age = 60
};

// Call the C function
IntPtr resultPtr = func_struct_pointer(ref dataWithPointer1, "Wang"); // pointer 前 8 byte 為dataWithPointer1.name的位址
// 觀察 dataWithPointer1/dataWithPointer2 內容是否改變            
StructWithPointer dataWithPointer2 = Marshal.PtrToStructure<StructWithPointer>(resultPtr); // 將 pointer 的內容複製到 struct
```

## ToDo

## Reference

- [Calling All Stations](https://www.codeproject.com/Articles/843839/Calling-All-Stations)
- [**Call Unmanaged DLLs from C#, Killing Processes Cleanly**](https://learn.microsoft.com/en-us/archive/msdn-magazine/2002/august/c-q-a-call-unmanaged-dlls-from-csharp-killing-processes-cleanly)
- [如何使用結構Struct](https://opensourcedoc.com/c-programming/struct/)
- [C 語言：結構（struct）自訂不同資料型態綁一起](https://kopu.chat/c-%E8%AA%9E%E8%A8%80%EF%BC%9A%E7%B5%90%E6%A7%8B%EF%BC%88struct%EF%BC%89%E8%87%AA%E8%A8%82%E4%B8%8D%E5%90%8C%E8%B3%87%E6%96%99%E5%9E%8B%E6%85%8B%E7%B6%81%E4%B8%80%E8%B5%B7/)
- [不能作为非托管结构进行封送处理;无法计算有意义的大小或偏移量](https://blog.csdn.net/bugDemo/article/details/18036147)
- [How should I declare this C struct for interop?
](https://stackoverflow.com/questions/1702900/how-should-i-declare-this-c-struct-for-interop)
- [How to fill an array of structure in C# and send it to C++ Dll](https://www.codeproject.com/Questions/997021/How-to-fill-an-array-of-structure-in-Csharp-and-se)
- [C# Marshal.PtrToStructure方法代码示例](https://vimsky.com/examples/detail/csharp-method-system.runtime.interopservices.marshal.ptrtostructure.html)
- [Reading a complex struct from C++ DLL to C# project](https://www.codeproject.com/Questions/1352299/Reading-a-complex-struct-from-Cplusplus-DLL-to-Csh)
- [How do I use DLLImport with structs as parameters in C#?](https://stackoverflow.com/questions/674718/how-do-i-use-dllimport-with-structs-as-parameters-in-c)
- [dllexport of a structure](https://cboard.cprogramming.com/cplusplus-programming/120249-dllexport-structure.html)
:::spoiler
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
    
typedef struct SimpleStruct SimpleStruct;
struct SimpleStruct
{
    int money;
    int age;
};

//export function
DllExport int  func_add(int a, int b); 
DllExport int  func_sub(int a, int b);
```

**Source Code**

:warning: ***Must include the header file***

```clike=
#include <stdio.h>  
#include <string.h> 
#include "myfunction.h" //  Must to include header
int func_add(int a, int b)
{
    return a + b;
}

int func_sub(int a, int b)
{
    return a - b;
}

int func_simple_struct(SimpleStruct *myData)
{
    // Your function implementation here
    myData->age = 100;
    myData->money = 200;
    return myData->age + myData->money;
}
```

#### 選擇Release/X64

![Configuration Mangaer as Release/X64](https://hackmd.io/_uploads/SJLHrth46.png)

#### **Compile完會看到產生的Dll檔**

![C](https://hackmd.io/_uploads/rkIVw924p.png)

![Compile Output](https://hackmd.io/_uploads/HyjwDqh4a.png)

#### **Use Dll Export Viewer to Verify if variables/function was exported**

[**Dll Export Viewer**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/Tool):arrow_left:

![verify dll](https://hackmd.io/_uploads/HJfip3hVp.png)
:::

### Import C Code Dll in C Sharp

[**Download example**](https://github.com/billwanggithub/Dll-Test/tree/d97c3520e7f774f5406561c0c952480fe7ec2422/Dll%20Client%20Test):arrow_left:

:::spoiler
#### Creat Winform Project. Add the Dll you want to your project and Set ***Copy Always***

![image](https://hackmd.io/_uploads/BJkb69hEp.png)

#### Add the following code to import Function

***宣告Dll Function***

```csharp=
//宣告成struct, not Class
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct SimpleStruct
{
    public int money; // int : 4 bytes
    public int age;
}

const string DllPath = "MyDll.dll";
[DllImport(DllPath, CallingConvention = CallingConvention.Cdecl)]
public static extern int func_add(int a, int b);
[DllImport(DllPath, CallingConvention = CallingConvention.Cdecl)]
public static extern int func_sub(int a, int b);
```

***Use Imported Function***

```csharp=
// Test simple functions
int sum = 0;
int sub = 0;
sum = func_add(19, 5);
sub = func_sub(19, 5);

// Test SimpleStruct
SimpleStruct data = new SimpleStruct
{
    money = 10,
    age = 25
};

// 觀察 data 內容是否被改
int result = func_simple_struct(ref data);
```

#### Compile as X64 & Run

![Run App](https://hackmd.io/_uploads/HyzfRqh4a.png)
:::

### References

- [Export C functions for use in C or C++ language executables](https://learn.microsoft.com/en-us/cpp/build/exporting-c-functions-for-use-in-c-or-cpp-language-executables?view=msvc-170)
- [Walkthrough: Create and use your own Dynamic Link Library (C++)](https://docs.microsoft.com/en-us/cpp/build/walkthrough-creating-and-using-a-dynamic-link-library-cpp)
- [Passing Structures](https://learn.microsoft.com/en-us/dotnet/framework/interop/passing-structures?redirectedfrom=MSDN)
- [在 Visual Studio 2019 中建立和執行 C 專案](https://opensourcedoc.com/windows-programming/use-vs2019-for-c-projects/)
- [Using dllimport and dllexport in C++ Classes](https://msdn.microsoft.com/zh-tw/library/81h27t8c.aspx)
- [Determine Which Exporting Method to Use](https://msdn.microsoft.com/zh-tw/library/900axts6.aspx)
- [Win32 API: DLL - 2020
](http://www.bogotobogo.com/Win32API/Win32API_DLL.php)

## Using struct pointer

| C                    | C#                      |
| -------------------- | ----------------------- |
| SimpleStruct *myData | ref SimpleStruct myData |

***C Code***
Header File

```clike=
/* Header File*/
typedef struct SimpleStruct SimpleStruct;
struct SimpleStruct
{
int money;
int age;
};

DllExport int func_simple_struct(SimpleStruct* myData);
```

Code

```clike=
/* C code*/
int func_simple_struct(SimpleStruct *myData)
{
// Your function implementation here
myData->age = 100;
myData->money = 200;
return 9999;
}
```

***C Sharp***

```csharp=
//宣告引用dll function, 使用ref for pointer
[DllImport(DllPath, CallingConvention = CallingConvention.Cdecl)]
public static extern int func_simple_struct(ref SimpleStruct myData);

//宣告成struct, not Class
[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct SimpleStruct
{
    public int money; // int : 4 bytes
    public int age;
}

// Test SimpleStruct
SimpleStruct data = new SimpleStruct
{
    money = 10,
    age = 25
};

// 觀察 data 內容是否被改
int result = func_simple_struct(ref data);
```

## Using struct(pointer inside) pointer

*Struct*
| C | C#  |
|-|-|
| char *name; | \[MarshalAs(UnmanagedType.LPStr)\]   public   string name;  |

*Function*
| C/C++                                                                              | C#                                                                                |     |     |     |
| ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --- | --- | --- |
| pointer                                                                            | ref                                                                               |     |     |     |
| StructWithPointer* func_struct_pointer(StructWithPointer* data1, char* lastName) | IntPtr   func\_struct\_pointer(ref   StructWithPointer data1,   string lastName); |     |     |     |

:::info
C#
- 取得pointer
`IntPtr resultPtr =   func_struct_pointer(ref dataWithPointer1,   "Wang");`
- pointer對應到`struct`
`StructWithPointer dataWithPointer2 = Marshal.PtrToStructure<StructWithPointer>(resultPtr);`

:::

***C Code***
Header file

```clike=
typedef struct StructWithPointer StructWithPointer;
struct StructWithPointer
{
    char *name;
    int age;
};

DllExport StructWithPointer* func_struct_pointer(StructWithPointer* data1, char* lastName);
```

Code

```clike=
StructWithPointer* func_struct_pointer(StructWithPointer* data1, char* lastName)
{
    
    StructWithPointer* data2 = (StructWithPointer*)malloc(sizeof(StructWithPointer));

    // Check if the allocation was successful
    if (data2 != NULL)
    {
        // Copy the values from data1 to data2
        data2->age = data1->age + 10;
        // Assign data1->name to data2->name
        data2->name = "Bill Wang";

        // Return the pointer to the allocated memory
        return data2;
    }
    else
    {
        // Handle the case where memory allocation failed
        // For example, you might return NULL or take appropriate action
        return NULL;
    }
}
```

***C Sharp***

```csharp=
[StructLayout(LayoutKind.Sequential, CharSet = CharSet.Unicode, Pack = 1)]
public struct StructWithPointer
{
    [MarshalAs(UnmanagedType.LPStr)]
    public string name;  // Marshaled as LPStr (null-terminated ANSI string)

    public int age;
}

[DllImport(DllPath, CallingConvention = CallingConvention.Cdecl)]
public static extern IntPtr func_struct_pointer(ref StructWithPointer data1, string lastName);

// Test func_struct_pointer
StructWithPointer dataWithPointer1 = new StructWithPointer
{
    name = "Bill", // pointer: 64 bit address
    age = 60
};

// Call the C function
IntPtr resultPtr = func_struct_pointer(ref dataWithPointer1, "Wang"); // pointer 前 8 byte 為dataWithPointer1.name的位址
// 觀察 dataWithPointer1/dataWithPointer2 內容是否改變            
StructWithPointer dataWithPointer2 = Marshal.PtrToStructure<StructWithPointer>(resultPtr); // 將 pointer 的內容複製到 struct
```

## ToDo

## Reference

- [Calling All Stations](https://www.codeproject.com/Articles/843839/Calling-All-Stations)
- [**Call Unmanaged DLLs from C#, Killing Processes Cleanly**](https://learn.microsoft.com/en-us/archive/msdn-magazine/2002/august/c-q-a-call-unmanaged-dlls-from-csharp-killing-processes-cleanly)
- [如何使用結構Struct](https://opensourcedoc.com/c-programming/struct/)
- [C 語言：結構（struct）自訂不同資料型態綁一起](https://kopu.chat/c-%E8%AA%9E%E8%A8%80%EF%BC%9A%E7%B5%90%E6%A7%8B%EF%BC%88struct%EF%BC%89%E8%87%AA%E8%A8%82%E4%B8%8D%E5%90%8C%E8%B3%87%E6%96%99%E5%9E%8B%E6%85%8B%E7%B6%81%E4%B8%80%E8%B5%B7/)
- [不能作为非托管结构进行封送处理;无法计算有意义的大小或偏移量](https://blog.csdn.net/bugDemo/article/details/18036147)
- [How should I declare this C struct for interop?
](https://stackoverflow.com/questions/1702900/how-should-i-declare-this-c-struct-for-interop)
- [How to fill an array of structure in C# and send it to C++ Dll](https://www.codeproject.com/Questions/997021/How-to-fill-an-array-of-structure-in-Csharp-and-se)
- [C# Marshal.PtrToStructure方法代码示例](https://vimsky.com/examples/detail/csharp-method-system.runtime.interopservices.marshal.ptrtostructure.html)
- [Reading a complex struct from C++ DLL to C# project](https://www.codeproject.com/Questions/1352299/Reading-a-complex-struct-from-Cplusplus-DLL-to-Csh)
- [How do I use DLLImport with structs as parameters in C#?](https://stackoverflow.com/questions/674718/how-do-i-use-dllimport-with-structs-as-parameters-in-c)
- [dllexport of a structure](https://cboard.cprogramming.com/cplusplus-programming/120249-dllexport-structure.html)
