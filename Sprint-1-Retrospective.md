Luego del desarrollo del sprint 1, en el que se presentaron numerosos problemas a resolver de último minuto se decidió, a los fines de evitar ciertos problemas y de no cargar su resolución implícitamente a una sola persona, decidimos reforzar, por un lado el recuerdo de normas previas sobre el flow,  así como  incorporar a este otras reglas nuevas que adjuntamos a continuación y que pretenden organizar el trabajo, y estipular comunicaciones y formas de operar obligatorias para un buen trabajo colaborativo:


![image](https://github.com/Gaghyta/VIRTUAL-TRENDS-Proyecto-ISPC-Mobile/assets/63260839/2642c987-731e-4f99-8ebf-ce4d6737a557)


1	NO USAR git push --force <nombre_remoto> <nombre_rama_local>:<nombre_rama_remota> (Se establece como norma no hacer pusheos forzados porque se sobre escribe todo el historial de commits y, lo principal, se rompe el código. Es un comando que se usa en situaciones extremas y que debe ser usado con mucho conocimiento. Si git no deja hacer el merge es porque tiene un motivo. Descubrir cuál es o pedir ayuda. NUNCA GIT PUSH --FORCE)  
2	NO TRABAJAR NUNCA SOBRE RAMA AJENA Y NUNCA HACER UN PUSH A LA RAMA AJENA REMOTA  (Lo único que puede llegar a hacerse, y con previa consulta y consentimiento, es descargar la rama ajena en la local y hacer a partir de ella una nueva branch y trabajar en esa nueva branch. Pero NO es el camino estándar. No debería trabajar sobre ninguna rama ajena. A lo sumo se pide a la persona que tiene la rama actualizada si puede llevar sus cambios a la rama colaborativa.  
3	NO HACER MERGE EN RAMAS COLABORATIVAS COMO MAIN O DEV-SPRINTX SIN PROBAR Y REVISAR TODO EL CODIGO. El código se rompe y no se ve ninguna pantalla. Si yo no puedo probar y demostrar que mi código en mi computadora está correcto y/o igual a como estaba previo a mis modificaciones, NUNCA DEBO SUBIR EL CÓDIGO A LA RAMA COLABORATIVA, LO DEJO EN MI PROPIA RAMA PERSONAL (cuya función es tener el código de proceso)  
4	EL ÚLTIMO DÍA BAJO NINGUNA CIRCUNSTANCIA  HACER MERGE A RAMAS COLABORATIVAS SIN AVISAR Y PROBAR
		 
5	TRABAJAR RAMAS AUXILIARES PARA PROBAR ALGUN MERGE (lo que se conecta con el punto siguiente)

6	SI QUIERO TENER LAS ACTUALIZACIONES DE LA RAMA COLABORATIVA PARA PODER VER TODO EL CODIGO EN MI RAMA PERSONAL LOCAL, Y QUIERO VER CÓMO SE VE ALGO QUE NO PUEDO PROBAR, PERO TENGO MIEDO, Y NO QUIERO, AFECTAR MI PROPIA RAMA PERSONAL, DEBO HACER UNA NUEVA RAMA PARA HACER LA UNION Y MERGE. En este caso el merge se hace sobre la nueva rama, ej : CA-Sp2_rama_prueba (que esta hecha a partir de la rama personal del sprint actualizada, ej devSp2-CAntonini) y se traen a esta rama, mediante "git merge dev-Sprint2" los últimos cambios de la colaborativa (dev-Sprint2). Si el merge entre mi rama y la dev sale mal, porque tengo dudas de haber resuelto mal los conflictos, o aceptado cambios que no quería aceptar, queda este resultado de código "mal mergeado" en una rama auxiliar que no es ni la propia ni la colaborativa. Salvaguardando así el trabajo propio y ajeno.   

7       Si mi push o aporte por algo rompió el código colaborativo debo estar disponible para solucionar el problema.
	 
8	SI NO ESTOY SEGURO DE LO QUE ESTOY HACIENDO: NO HACER PUSH MERGE EN MOMENTOS DONDE SÉ QUE DEBO AUSENTARME O EN MOMENTOS DONDE NADIE ME PUEDE ASISTIR. Intento siempre, y con tiempo prudencial, pedir ayuda, y mandar explicación y capturas del problema.

