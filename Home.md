Here’s how you can format your **installation and uninstallation guide** for FLTK **GitHub documentation**, similar to a `README.md` or a `wiki` entry.

---

# **FLTK 1.4.1 Installation Guide (Windows)**
This guide explains how to install and uninstall **FLTK 1.4.1** on Windows using **CMake** and **NMake**.

## **📌 Prerequisites**
Ensure you have the following installed:
- **[[Visual Studio (full IDE)](https://visualstudio.microsoft.com/)](https://visualstudio.microsoft.com/)** or **[[Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)](https://visualstudio.microsoft.com/visual-cpp-build-tools/)**
- **[[CMake](https://cmake.org/download/)](https://cmake.org/download/)**
- **[[Git](https://git-scm.com/downloads)](https://git-scm.com/downloads)** (for cloning FLTK source)

---

## **🚀 Installation Steps**
### **1️⃣ Clone the FLTK Repository**
Open a **Command Prompt (cmd)** or **PowerShell**, and run:
```sh
git clone https://github.com/fltk/fltk.git
```
This downloads the FLTK source code into `C:\fltk`.

---

### **2️⃣ Build FLTK Using CMake & NMake**
#### **Navigate to the FLTK directory:**
```sh
cd C:\fltk
```
#### **Create and enter a build directory:**
```sh
md build
cd build
```

---

### **3️⃣ Configure the Build**
Run one of the following commands depending on your build type:

- **For Debug libraries**:
  ```sh
  cmake -G "NMake Makefiles" ..
  ```
- **For Release libraries**:
  ```sh
  cmake -G "NMake Makefiles" -DCMAKE_BUILD_TYPE=Release ..
  ```

🔹 **(Optional: Change Installation Directory)**  
By default, FLTK installs to `C:\Program Files (x86)\FLTK\`. To install it in a custom path (`C:\my\fltk\install\path`), use:
```sh
cmake -G "NMake Makefiles" -DCMAKE_INSTALL_PREFIX="C:/my/fltk/install/path" ..
```

---

### **4️⃣ Build and Install FLTK**
1. **Compile FLTK**:
   ```sh
   nmake
   ```
2. **Install FLTK** (copies files to the installation directory):
   ```sh
   nmake install
   ```
   By default, this installs FLTK in:
   ```
   C:\Program Files (x86)\FLTK\
   ```

---

## **🚫 Uninstallation Steps**
### **Option 1: Use `install_manifest.txt`**
FLTK's CMake installation keeps a record of all installed files in:
```
C:\fltk\build\install_manifest.txt
```
To uninstall FLTK, run the following batch script:

#### **Create a file `uninstall_fltk.bat` with:**
```bat
@echo off
setlocal enabledelayedexpansion

set MANIFEST_FILE=C:\fltk\build\install_manifest.txt

if not exist "%MANIFEST_FILE%" (
    echo ERROR: install_manifest.txt not found!
    exit /b 1
)

for /f "delims=" %%F in (%MANIFEST_FILE%) do (
    if exist "%%F" (
        echo Deleting: %%F
        del /f /q "%%F"
    ) else (
        echo Not found: %%F
    )
)

for /f "delims=" %%D in ('sort %MANIFEST_FILE% /r') do (
    set DIR_PATH=%%D
    for %%X in (!DIR_PATH!) do set "PARENT_DIR=%%~dpX"
    if exist "!PARENT_DIR!" (
        rmdir "!PARENT_DIR!" 2>nul
    )
)

echo FLTK Uninstallation Complete.
exit /b 0
```
#### **Run the script as Administrator:**
```sh
uninstall_fltk.bat
```

---

### **Option 2: Manually Delete FLTK**
If you installed FLTK in the **default path**, simply delete:
```sh
rmdir /s /q "C:\Program Files (x86)\FLTK\"
```
For a **custom install path**, delete that directory instead.

---

## **✅ Summary**
1. **Clone FLTK** → `git clone https://github.com/fltk/fltk`
2. **Build & Install** → `cmake`, `nmake`, `nmake install`
3. **Uninstall** → Use `install_manifest.txt` or manually delete the FLTK directory.

---

🎯 **FLTK is now installed!** You're ready to build FLTK-based applications. 🚀  
If you face any issues, check the **FLTK documentation** at [https://www.fltk.org/](https://www.fltk.org).  

---

This `README.md`-style guide is **GitHub-friendly**, using **Markdown formatting**, **code blocks**, and clear step-by-step instructions. Let me know if you want any improvements! 🚀
