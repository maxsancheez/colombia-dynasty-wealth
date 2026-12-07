# Resumen en español

De la abundancia a la nada en tres generaciones: qué hicieron los Vanderbilt, qué hicieron los Rockefeller y qué se puede aplicar en Colombia. Es material educativo y no constituye asesoría legal, tributaria ni de inversión.

## La idea del reel

El punto de partida fue un reel de [@lex42.co](https://www.instagram.com/reel/DdJ2GXbRzFz/). Según el video, los Vanderbilt no perdieron su fortuna en una quiebra; la gastaron y la fueron dividiendo entre cada vez más herederos, hasta que en 1973 se reunieron 120 descendientes y ninguno era millonario. A los Rockefeller se les atribuye lo contrario: un fondo que no se divide, herederos que piden prestado con pagaré e intereses, y seguros de vida que vuelven a llenar el fondo cuando alguien muere. En EE. UU. esa estructura se vende como el *Rockefeller Waterfall*.

## Lo que pude verificar

La parte legal del reel es correcta. El art. 1230 num. 2 del Código de Comercio prohíbe las fiducias con beneficiarios sucesivos, y el límite de 20 años de la fiducia fue derogado por la Ley 1328 de 2009 (art. 101). Desde la Ley 1934 de 2018, la mitad de la herencia es legítima de los legitimarios (los descendientes o, si no los hay, los ascendientes) y la otra mitad es de libre disposición.

La parte histórica es más floja. Lo de "120 descendientes y ningún millonario" viene de una sola fuente, el historiador de la familia Arthur T. Vanderbilt II. Y no encontré ningún documento que vincule el "Waterfall" con seguros a los Rockefeller; lo documentado son los fideicomisos de 1934 y 1952, la oficina familiar y la filantropía. Lo de los seguros aparece casi solo en páginas de aseguradoras.

## Cómo se adapta en Colombia

La idea central es que los bienes no se dividen aunque la propiedad sí. Los activos se aportan a una sociedad holding familiar (S.A.S., Ley 1258 de 2008) y los herederos reciben acciones, con lo que se cumple la legítima sin partir la sociedad. Los estatutos pueden incluir restricciones a la negociación de acciones, autorización previa para transferirlas, derecho de preferencia y acciones preferenciales sin voto. Encima de eso va un protocolo de familia con consejo de familia, política de dividendos, política de préstamos y reglas para emplear a familiares.

Si un heredero necesita dinero, la holding le presta con pagaré y con un interés igual o mayor a la DTF (9,09 % para 2026, art. 35 E.T.); si no se cobra, la DIAN presume ese interés de todos modos. Un seguro de vida sobre los padres da la liquidez para pagar el 15 % de ganancia ocasional de la herencia sin tener que vender bienes de afán, aunque la indemnización solo está exenta hasta 3.250 UVT por beneficiario. De manera opcional se puede usar una fiducia mercantil de administración, que ya no tiene tope de 20 años, siempre que los beneficiarios sean concurrentes y no en fila. El testamento sirve para dirigir la mitad de libre disposición y para hacer la partición asignando acciones (art. 1375 C.C.).

## Qué muestra la simulación

Simulé 5 generaciones con 3 hijos por heredero (los detalles están en el [README](README.md#the-simulation)). Partiendo de 100, esto es lo que le queda a cada heredero en la quinta generación:

| Modelo | Riqueza por heredero en la generación 5 (inicio = 100) |
|---|---:|
| Vanderbilt: dividir y gastar 7 % | 0,02 |
| Colombia sin estructura, gasto del 4 % | 0,66 |
| Colombia con holding + protocolo | 1,96 |
| "Waterfall" en EE. UU. | 15,40 |

Lo que más me llamó la atención es que gastar menos de lo que rinde el patrimonio pesa más que cualquier estructura legal. La familia colombiana sin estructura termina unas 30 veces mejor que los Vanderbilt solo por gastar 4 % en vez de 7 %. La estructura ayuda a que la fortuna no se fragmente, pero el impuesto del 15 % en cada sucesión hace que la versión colombiana rinda bastante menos que la estadounidense.

Basado en el [reel de @lex42.co](https://www.instagram.com/reel/DdJ2GXbRzFz/), 11 de septiembre de 2026.
