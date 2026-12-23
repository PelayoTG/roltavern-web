# Contenido del SRD 5.1 en español

El fichero `dnd5e_srd51_es.json` se ha generado automáticamente a partir del
*Documento de referencia del sistema 5.1* (SRD 5.1) en español, publicado por
Wizards of the Coast bajo la licencia Creative Commons Attribution 4.0 International
(CC-BY-4.0): https://creativecommons.org/licenses/by/4.0/legalcode

Atribución requerida por la licencia:

> This work includes material taken from the System Reference Document 5.1 ("SRD 5.1")
> by Wizards of the Coast LLC and available at
> https://dnd.wizards.com/resources/systems-reference-document. The SRD 5.1 is licensed
> under the Creative Commons Attribution 4.0 International License available at
> https://creativecommons.org/licenses/by/4.0/legalcode.

Contiene: monstruos (bestiario completo, criaturas varias y PNJ), conjuros, objetos
mágicos, equipo mundano (armaduras, armas, equipo de aventureros, herramientas,
monturas y vehículos) y estados. Cualquier error de extracción puede corregirse editando la
entrada en la app (se guarda como copia del usuario sin tocar el original).

Los conjuros (319, de ellos 24 trucos) se generan con `tool/importar_conjuros_srd.dart` a partir de
https://media.wizards.com/2023/downloads/dnd/SRD_CC_v5.1_ES.pdf. Cambios respecto al original:
la escuela "Ilusionismo" aparece como "Ilusión" y las tablas se han pasado a texto.

Los monstruos, los objetos y los estados se generan con `tool/importar_fichas_srd.dart` a partir del
mismo PDF. Cambios respecto al original: la rareza "infrecuente" aparece como "Poco común" y las
demás en masculino; si un objeto tiene varias rarezas, se guarda la primera y su descripción empieza
con una línea "Rareza:" que las explica todas; las tablas y los recuadros se han pasado a texto; y el
texto general sobre una criatura de los apéndices está en su descripción.
