Building a Wnmp release is a time consuming task, this will show you how to build a Wnmp release.

# Requirements
* Microsoft Visual Studio 2013 or express version
* Inno Setup 5.4

### Optional requirements
* Visual Studio 2008 (If you want to compile CertGen)

1. Get the latest version of Wnmp
   ```bash
   git clone https://github.com/wnmp/wnmp.git
   ```

2. Then switch to the latest tag
   ```bash
   git checkout tags/2.0.9
   ```

3. Build Wnmp
   ```bash
   cd <path to wnmp repo>
   msbuild Wnmp\Wnmp.csproj /p:Configuration=Release
   ```

4. Install a previous version of Wnmp
   1. Download it from https://github.com/wnmp/wnmp/releases/latest
   2. Then install it

5. (Optional) Put the newly compiled version of Wnmp into the place you installed Wnmp

6. (Optional) Replace Nginx, MariaDB, or PHP with whatever version you want and make modifications that you want

7. Build the Wnmp installer
   ```bash
   issc "<Wnmp install path>\contrib\Wnmp Installer.iss"
   ```

8. Feel free to do with want you want with your Wnmp release in accordance with the GPL v3 that should be at "<drive dir>/Wnmp Output/Wnmp-xxxx"