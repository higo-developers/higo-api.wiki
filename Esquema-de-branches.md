Los repositorios contarán con dos ramas protegidas:
- master
- develop

Para aquellos casos en los que se desarrolle una nueva característica de la aplicación, se creará una nueva rama partiendo de **develop** y el nombre de la misma deberá contar con la siguiente estructura:

<pre>
feature/[id]-[descripcion_en_snake_case]
</pre>

Donde [id] y [descripcion_en_snake_case] corresponderán a una historia de [FeatureMap](https://www.featuremap.co/m/O2NnbQ/airbnb-de-vehiculos).

_Ejemplo:_

<pre>
feature/35-busqueda_de_vehiculos
</pre>

Terminado el desarrollo de la característica, se deberá crear un pull request contra **develop**, el cual tendrá que contar con al menos dos aprobaciones para poder mergear el nuevo contenido.

Al final del sprint, se deberá crear un pull request de **develop** a **master** para impactar los desarrollos. El pull request deberá contar con la mismas condiciones mencionadas anteriormente para poder hacer el merge.