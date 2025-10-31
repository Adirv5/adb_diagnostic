# adb_diagnostic
inicio de rama para auditar android  con adb debug

  
  
ADB (Android Debug Bridge) es una herramienta de línea de comandos que permite la comunicación directa y avanzada entre un PC y un dispositivo Android. Es fundamental tanto para desarrolladores como para usuarios avanzados, ya que facilita diagnóstico, reparación, personalización y control del sistema. A continuación, se detallan los pasos y técnicas esenciales para resolver problemas comunes usando ADB.
## 1. Verificación de Conexión y Detección de Dispositivos  
- **Activar la depuración USB**: En el dispositivo Android, ve a **Ajustes > Acerca del teléfono**, pulsa varias veces sobre **Número de compilación** hasta habilitar **Opciones de desarrollador**, y activa **Depuración USB**.    
- **Listado de dispositivos conectados**:  
  
```bash
adb devices
```
* Resultado esperado: el ID del dispositivo y su estado `device`.    
  * Problemas: Si no aparece, revisa cable USB, drivers instalados, o reinicia el servidor ADB:  
```bash
adb kill-server
adb start-server
```
- **Conexión inalámbrica (Android 11+)**:  
  
```bash
adb pair ip_dispositivo:puerto
adb connect ip_dispositivo:puerto
```
## 2. Reinicios y Modos de Arranque  
- **Reiniciar dispositivo en modo normal, recovery o bootloader**:  
  
```bash
adb reboot
adb reboot recovery
adb reboot bootloader
```
- **Modo recovery**: Permite hacer wipes, restaurar sistema o instalar actualizaciones.    
- **Modo bootloader / fastboot**: Para flashear firmware o un nuevo recovery cuando el sistema está dañado.  
  
## 3. Manejo de Aplicaciones y Bloatware  
- **Instalar APK desde PC**:  
  
```bash
adb install ruta/app.apk
```
- **Desinstalar app por paquete**:  
  
```bash
adb uninstall nombre.paquete
```
- **Gestión avanzada de permisos y apps del sistema**:  
  
```bash
adb shell pm list packages                  # listar paquetes
adb shell pm uninstall nombre.paquete      # desinstalar
adb shell pm grant nombre.paquete permiso  # conceder permiso
adb shell pm revoke nombre.paquete permiso # revocar permiso
```
- **Ejecutar o detener apps**:  
  
```bash
adb shell am start -n paquete/.Actividad     # iniciar
adb shell am force-stop paquete              # detener
```
## 4. Diagnóstico y Registro de Errores  
- **Ver logs del sistema en tiempo real**:  
  
```bash
adb logcat
adb logcat > logcat.txt   # guardar registro completo
```
- **Generar reporte de errores completo**:  
  
```bash
adb bugreport report.zip
```
- Perfecto para identificar fallos al instalar apps o problemas de arranque.  
  
## 5. Transferencia de Archivos  
- **Subir archivos al dispositivo**:  
  
```bash
adb push ruta_local ruta_destino_en_dispositivo
```
- **Descargar archivos del dispositivo**:  
  
```bash
adb pull ruta_origen ruta_local
```
- Útil para backups, recuperación o pruebas.  
  
## 6. Capturas de Pantalla y Grabación  
- **Captura de pantalla**:  
  
```bash
adb shell screencap /sdcard/screen.png
adb pull /sdcard/screen.png
```
- **Grabar pantalla**:  
  
```bash
adb shell screenrecord /sdcard/recording.mp4
adb pull /sdcard/recording.mp4
```
## 7. Reparación de Bootloop o Fallos Críticos  
- Intentar **wipe cache** o **factory reset** desde Recovery.    
  
```bash
adb reboot recovery
# luego opciones wipe cache partition o wipe data/factory reset  
```
- Si ADB es accesible, reiniciar a Recovery o flashear un nuevo recovery (TWRP o CWM) usando fastboot:  
  
```bash
fastboot flash recovery recovery.img
fastboot reboot
```
- En casos donde el dispositivo no es detectado: verificar drivers, cable, puerto o usar herramientas del fabricante.  
  
## 8. Buenas Prácticas de Seguridad  
- Conecta solo dispositivos confiables.    
- Haz **copias de seguridad** antes de realizar operaciones críticas.    
- Conoce los comandos antes de ejecutarlos para evitar pérdida de datos o daño del dispositivo.    
  
### Conclusión  
El uso metódico de ADB permite resolver problemas frecuentes como dispositivos no detectados, fallos de aplicaciones, bloqueos del sistema (bootloop), transferencias de archivos, ajustes profundos y diagnósticos avanzados. Dominar tanto los comandos básicos como las herramientas avanzadas (`pm`, `am`, `dpm`, `logcat`) otorga control total del dispositivo y reduce la dependencia de software externo.  
Referencias y guías adicionales pueden encontrarse en:  
- [Guía completa de ADB - TodoAndroid](https://www.todoandroid.es/comandos-adb-para-identificar-y-resolver-fallos-en-android-guia-completa/)    
- [Android Developers - ADB](https://developer.android.com/tools/adb?hl=es-419)    
- [Reparar Bootloop en Android con ADB](https://androidayuda.com/android/tutoriales/guia-completa-para-reparar-el-bootloop-en-android-usando-adb-y-recovery/)

Source(s):  
[^1^]: https://www.todoandroid.es/comandos-adb-para-identificar-y-resolver-fallos-en-android-guia-completa/  
[^2^]: https://developer.android.com/tools/adb?hl=es-419  
[^3^]: https://www.todoandroid.es/android-debug-bridge-adb-guia-completa-de-comandos-y-ejemplos-en-espanol/  
[^4^]: https://androidayuda.com/android/tutoriales/guia-completa-para-reparar-el-bootloop-en-android-usando-adb-y-recovery/
