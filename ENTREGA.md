## EVIDENCIA OPENSPEC

``` bash
openspec --version
1.4.1
```

``` bash
ls -R openspec/

Directory: C:\Users\virmp\ai4devs-openspec-sandbox-2026-06\openspec


Mode                 LastWriteTime         Length Name                                                                                                                                                                                  
----                 -------------         ------ ----                                                                                                                                                                                  
d-----         6/17/2026   1:50 PM                changes                                                                                                                                                                               
d-----         6/17/2026   1:50 PM                specs                                                                                                                                                                                 
-a----         6/17/2026   1:50 PM            573 config.yaml                                                                                                                                                                           


Directory: C:\Users\virmp\ai4devs-openspec-sandbox-2026-06\openspec\changes


Mode                 LastWriteTime         Length Name                                                                                                                                                                                  
----                 -------------         ------ ----                                                                                                                                                                                  
d-----         6/17/2026   1:50 PM                archive
```



## PLANTILLA 3 PILARES

*Micro-tarea:* Función de formateo de fechas (ISO → "hace X minutos")
*Pilar 1 — Herramienta:* Claude
 ¿Por qué esta y no otra? Porque no la suelo usar habitualmente y quería probarla
*Pilar 2 — Contexto:* ¿Qué información estás aportando? (lenguaje, framework, restricciones, ejemplos…) El lenguaje en el que quiero que haga la función
 ¿Hay algo del contexto que has decidido omitir conscientemente? No, no he dejado sin omitir ningún dato conscientemente
*Pilar 3 — Prompt:* ¿Cómo lo estructuras? (estilo, formato de salida, ejemplos…)
 Pega aquí el prompt final que vas a lanzar. 
 Mi prompt: quiero una función en python que haga un formateo de fechas convirtiendo de ISO a hace X minutos
*Resultado:* ¿Funcionó a la primera o tuviste que iterar? Tuve que iterrar porque aplicó unos rangos por defecto (<60 segundos -> hace 45 segundos, <1 hora -> hace 5 minutos). Además consideró que la fecha se la iba a enviar en formato string y no hizo manejo de excepciones
 Una mejora que harías si volvieras a hacerlo. Le indicaría cómo quiero que aplique los rangos, el formato de la fecha que va a recibir y cómo tratar las excepciones



## OBSERVACIONES DE LA EXPLORACIÓN
No se me generó el archivo project.md y no tengo claro si es por algo de la instalación, versión,...
Me parece muy buena la gestión de las delta specs
En la fase de propose, si hay que refinar, ¿se vuelven a crear todos los artifacs del change o se modifican los que se crearon de primeras?