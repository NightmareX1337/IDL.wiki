Welcome to the IDL wiki!

API:
```D
/// Suspend a list of threads to safely read/write the process memory without causing data races. 
/// First parameter is a raw pointer to list of thread IDs, second is the length of it, and third is 
/// a BOOL (alias of int) value to indicate whether threads will be suspended (1) or resumed (0). 
/// Returns TRUE (1) on success, FALSE (0) otherwise. Note: This function modifies elements of threadIds 
/// param according to whether it was succesfully suspended/resumed. Calling it twice with the same array 
/// will result in a miserable failure. So, thread id array should be cloned before it's passed to this.
export extern(C) int SuspendThreadList(int* threadIds, int length, BOOL bSuspend) nothrow @nogc @system;

/// Reads data.txt content and sets the result to it's parameters. 
/// First parameter is the data.txt content (NOT the path!), 
/// second is the length of it, and so on. 
/// hMainWindow param is passed to MessageBox WinApi function.
export extern(C) int ReadDataTxt(
	wchar* dataTxtFile, int length, 
	ref ObjectData* objects, ref int objCount, 
	ref BackgroundData* backgrounds, ref int bgCount, 
	HWND hMainWindow) nothrow;

enum MsgType : ubyte
{
	Message,
	Error,
	Warning
}

alias Logger = extern(Windows) void function (const(char)*, const(char)*, MsgType);

/// Loads decrypted data to LF2's memory using Read/WriteProcessMemory WINAPI functions. Care should be taken to 
/// first call SuspendThreadList on the target process to avoid data races and possible crashes.
/// It's not possible to load images and sounds for objects. layer bitmaps are supported and bgm works in stages.
/// Other than that, this is pure magic.
export extern(C) int InstantLoad(
	char* data, int length, 
	int procId, 
	DataType dataType, 
	int datIndex, 
	ObjectType objType, 
	HWND hMainWindow,
	Logger logFunc) nothrow @system;
```

Pinvoke signatures for C#:

```C#
using System;
using System.Runtime.InteropServices;

namespace LF2
{
	public enum MsgType : byte
	{
		Message,
		Error,
		Warning
	}

	[UnmanagedFunctionPointer(CallingConvention.Winapi)]
	public delegate void Logger([MarshalAs(UnmanagedType.LPStr)]string msg, [MarshalAs(UnmanagedType.LPStr)]string title, MsgType msgType);

	internal static class IDL
	{
		[DllImport("IDL.dll", CharSet = CharSet.Ansi, CallingConvention = CallingConvention.Cdecl)]
		public static extern int InstantLoad(
			[MarshalAs(UnmanagedType.LPStr, SizeParamIndex = 1)]string data, int length,
			int procId,
			DataType dataType,
			int datId,
			ObjectType objType,
			IntPtr hMainWindow,
			[MarshalAs(UnmanagedType.FunctionPtr)]Logger logFunc);

		[DllImport("IDL.dll", CharSet = CharSet.Ansi, CallingConvention = CallingConvention.Cdecl)]
		public static extern int SuspendThreadList(
			[MarshalAs(UnmanagedType.LPArray, SizeParamIndex = 1)]int[] threads, int length, 
			int bSuspend);
		
		[DllImport("IDL.dll", CharSet = CharSet.Ansi, CallingConvention = CallingConvention.Cdecl)]
		public static extern int ReadDataTxt(
			[MarshalAs(UnmanagedType.LPWStr, SizeParamIndex = 1)]string dataTxtFile, int length,
			[MarshalAs(UnmanagedType.LPArray, SizeParamIndex = 3)]ref ObjectData[] objects, ref int objCount,
			[MarshalAs(UnmanagedType.LPArray, SizeParamIndex = 5)]ref BackgroundData[] backgrounds, ref int bgCount, 
			IntPtr hMainWindow);
	}

	[StructLayout(LayoutKind.Sequential)]
	public struct ObjectData
	{
		public int id;
		public ObjectType type;
		[MarshalAs(UnmanagedType.LPWStr)]
		public string file;
	}

	[StructLayout(LayoutKind.Sequential)]
	public struct BackgroundData
	{
		public int id;
		[MarshalAs(UnmanagedType.LPWStr)]
		public string file;
	}

	[StructLayout(LayoutKind.Sequential)]
	public struct DataTxt
	{
		[MarshalAs(UnmanagedType.LPArray)]
		public ObjectData[] objects;
		[MarshalAs(UnmanagedType.LPArray)]
		public BackgroundData[] backgrounds;
		public int objCount;
		public int bgCount;
	}
}
```