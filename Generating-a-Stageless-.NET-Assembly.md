# Generating a Stageless .NET Assembly

It's possible to generate stageless payloads although as of writing the process is not automated and a little tedious.

- Download ILMerge & the [latest Boolang release](https://github.com/boo-lang/boo/releases) to a Windows box
- Open the [stage.boo](../blob/master/core/teamserver/data/stage.boo) in any text editor
- Open the desired C2 channel from [teamserver/comms](../blob/master/core/teamserver/comms/) directory in any text editor
- Replace [line 63 in the stage.boo file](https://github.com/byt3bl33d3r/SILENTTRINITY/blob/master/core/teamserver/data/stage.boo#L63##) with the previously opened C2 Channel
- Compile ```stage.boo``` using the Boo Compiler with the following command (depending on the selected C2 Channel you might have to add more assembly references to the ```-r``` parameter):

  - ```boo_latest\booc.exe -r:System.Web.Extensions stage.boo```

- Create a new executable with ILMerge which will contain the compiled stager and the Boolang Dlls necessary for it to run with the following command

  - ```ILMerge.exe /out:stageless_st.exe /v4 .\stage.exe Boo.Lang.dll Boo.Lang.Compiler.dll Boo.Lang.Extensions.dll Boo.Lang.Parser.dll``` 
