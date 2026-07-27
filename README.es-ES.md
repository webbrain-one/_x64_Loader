# _x64_Loader
Utilizando la Ejecución de Shellcode Alternativa a Través de Callbacks

[Generación de Shellcode](https://github.com/AchocolatechipPancake/encode_payload "Shellcode Generation")

1. Ejecutar el script de shellcode
2. Insertar el resultado en main.cpp:
```
    char encryptedShellcode[] = "CHANGEME";
    char key[] = "CHANGEME";
    char cipherType[] = "CHANGEME";
```
3. Construir con Visual Studio

Verificación de Sandbox / XORorAES / EnumUILanguagesW & InitOnceExecuteOnce


https://docs.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-initonceexecuteonce   
https://docs.microsoft.com/en-us/windows/win32/api/winnls/nf-winnls-enumuilanguagesw
