The following registry keys handle the hash validation of the digital signatures for PowerShell scripts and portable executables. 
```
HKLM\SOFTWARE\Microsoft\Cryptography\OID\EncodingType 0\CryptSIPDllVerifyIndirectData\{603BCC1F-4B59-4E08-B724-D2C6297EF351}
HKLM\SOFTWARE\Microsoft\Cryptography\OID\EncodingType 0\CryptSIPDllVerifyIndirectData\{C689AAB8-8E78-11D0-8C47-00C04FC295EE}
```
The original registry entries for the keys above needs to be replaced with the following values:
```
DLL - C:\Windows\System32\ntdll.dll
FuncName - DbgUiContinue
```
![](https://pentestlab.files.wordpress.com/2017/10/bypass-hash-validation-registry-hijack.png?w=768)