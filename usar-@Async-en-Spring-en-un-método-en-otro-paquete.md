Esto es para el siguietne caso:
Se tiene la clase donde se crear el campo @Autowired y si la clase que se instancía está en otro paquete.
A mi no me dio error. Sí encontraba la clase, pero al momento de llamar el método, resultaba no ser asíncrono.

Lo que solucionó el problema, fue configurar para que Spring escanee el otro paquete también poniéndolo en `@ComponentScan`.


en el archivo de configuración que lleva la parte web es esto (después de la corrección):
```
@EnableAsync
@EnableWebMvc
@Configuration
@ComponentScan({"mx.controller", "mx.rest", "mx.business"})
```

