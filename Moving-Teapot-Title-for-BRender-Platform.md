The Moving Teapot Title is a smoke test for Magic Lantern. This page discusses how to build the title and run it using the Magic Lantern BRender target. 

## Build the Moving Teapot Demo

These instructions are used to build the Moving Teapot demo for the BRender target platform. 

See the _"$MLE_HOME\Titles\mtea\src\Readme.txt"_ for information on how to use the mastering tools for creating the Digital Playprint. Essentially, you want to:

1. cd _$MLE_HOME\Titles\mtea\src_
2. gengroup -l -d win32 win32:brender mtea.dwp actorid.h groupid.h 
3. genscene -l -d win32 win32:brender mtea.dwp sceneid.h 
4. genmedia -l -d win32 win32:brender mtea.dwp mtea.BOM 
5. gentables -d win32 win32:brender mtea.dwp 
6. genppscript -d win32 win32:brender mtea.dwp mtea.dpp mtea.tcl mlchunk 
7. gendpp -l -s win32 -d win32 win32:brender mtea.dwp win32\\\mtea.tcl 

Use _$MLE_HOME\Titles\mtea\build\msvc8\mtea.sln_ to build the Moving Teapot demo. 

## Execute the Moving Teapot Demo

To run from within Visual Studio: 

1. copy _$MLE_HOME\Titles\mtea\src\win32\mtea.dpp_ up one directory to _$MLE_HOME\Titles\mtea\src\mtea.dpp_, 
2. add _$BRENDER_PATH\\..\bin_ to the Visual Studio Executable Directory, 
3. select the **Execute Program** button from the Visual Studio Toolbar. 
4. you should see a rotating teapot with a mandrill texture map. 

To run from a command shell: 

1. copy _$MLE_HOME\Titles\mtea\src\win32\mtea.dpp_ up one directory to _$MLE_HOME\Titles\mtea\src\mtea.dpp_, 
2. cd _$MLE_HOME\Titles\mtea\src_
3. run _"..\build\msvc8\Release\mtea.exe mtea.dpp"_
4. you should see a rotating teapot with a mandrill texture map. 