# API

## ```enum hotwire_status_code```
Status codes

## ```struct hotwire_dll_t```
Holds the plaform-specific DLL handle, and dll load status

## ```struct hotwire_dll_t hw_dlopen(const char *file, int flags)```
Opens a DLL from ```file```, using ```flags``` if required. Flags are ignored on Windows, but should be used
for cross-platform support.

## ```void *hw_dlsym(struct hotwire_dll_t dll, const char *symbol)```
Retrieves a the symbol named ```symbol``` from the DLL, and returns a pointer to it

## ```enum hotwire_status_code hw_dlclose(struct hotwire_dll_t handle)```
Closes the DLL, freeing it from memory