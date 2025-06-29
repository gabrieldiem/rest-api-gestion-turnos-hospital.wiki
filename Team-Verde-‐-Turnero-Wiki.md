### Enlaces importantes

Entorno de **Producción** para **REST API**: https://api.9521.com.ar/verde-prod/version  
Entorno de **Test** para **REST API**: https://api.9521.com.ar/verde-test/version  

Entorno de **Producción** para **Telegram Bot**: https://t.me/TurneroVerdeProdBot  
Entorno de **Test** para **Telegram Bot**: https://t.me/TurneroVerdeTestBot  

Repo de para **REST API**: https://github.com/gabrieldiem/rest-api-gestion-turnos-hospital
Repo de para **Telegram Bot**: https://github.com/gabrieldiem/telegram-bot-gestion-turnos-hospital 

### Uptime

Link para status page: https://stats.uptimerobot.com/yRjKclDGyw

### Interfaz amigable: SwaggerUI

Para uso de las funcionalidades que el HMS debería realizar: [https://api.9521.com.ar/verde-test/swagger](https://api.9521.com.ar/verde-test/swagger)

### Definition of Ready:
Necesitamos:
- Criterios de aceptación.  
- Casos de error, mensajes de error.  
- Si requiere modificación de UI: conocer dónde tiene que estar ubicado, en qué páginas, prototipo/layout.  

### Definition of Done:
Se cumplieron los siguientes puntos:  
- Implementación completa con tests de los Gherkins.  
- Validación del PO en el ambiente de test para ponerlo en producción.  
- Corrección de posibles modificaciones requeridas por el PO sobre el trabajo hecho.  

### Conventional commits

Forma:
```
[feat|fix|refactor|acceptance-test|unit-test|chore|...]-<user-story-number>: <message>
```

Para nuevas versiones (con generación de tag):
Forma:
```
version-us-<user-story-number>: <message>
```