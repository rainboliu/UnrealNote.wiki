# Welcome to the UnrealNote wiki!

---

## 1 Shader Development 
### 1.1 Requests 
#### 1.1.1 Enable shader development mode
   * Open config file: __%EngineRootPath%\4.12\Engine\Config\ConsoleVariables.ini__  
   * and set:      __r.ShaderDevelopmentMode = 1__  

#### 1.1.2 Recompile Changed Shaders  
   * Global Shader: __Ctrl+Shift+.__ 
   * Material Shader: click the __Apply__ button in the material editor 

#### 1.1.3 Shader Compiling Thread Control  
   * Open config file: __BaseEngine.ini__, and edit _[DevOptions.Shaders]_ section 
   * __bAllowCompilingThroughWorkers__, Whether to launch SCW (Shader Compile Worker), if disabled, compiling will be __single-core__ 
   * __bAllowAsynchronousShaderCompiling__, Whether compiling shader on another thread in UE4 
   * If you want to step into the shader compiler, you should set both of these to _false_ 

### 1.2 Shader Debugging 
#### 1.2.1 Primary method 
   * modify a shader to output an intermediate, then visualize that with the appropriate __VisualizeTexture__ command, like:  

         OutColor = frac(WorldPosition / 1000);  

#### 1.2.2 Dumping debug info
   * Set __r.DumpShaderDebugInfo=1__ in config file: __ConsoleVariables.ini__ 
   * But it will generate many tiny files and folders
