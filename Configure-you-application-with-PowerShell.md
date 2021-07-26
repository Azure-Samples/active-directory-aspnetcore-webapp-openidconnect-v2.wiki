#### 1. On Windows run PowerShell and navigate to the solution's folder. 
#### 2. In PowerShell run:

       ```PowerShell
       Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process -Force
       ```
#### 3. Run the script to create your Azure AD application and configure the code of the sample application accordingly

       ```PowerShell
       cd .\AppCreationScripts\ 
   .\Configure.ps1
       ```

       > Other ways of running the scripts are described in [App Creation Scripts](./AppCreationScripts/AppCreationScripts.md)

#### 4. Open the Visual Studio solution and click start. That's it!
