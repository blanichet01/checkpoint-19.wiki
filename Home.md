# Heroku

Heroku es una plataforma en la nube, que brinda servicios para desplegar y administrar nuestras aplicaciones tecnologicas, admite diferentes lenguajes de programación como PHP, Python, Nodejs, Java, entre otros; lo cual ha hecho que sea una de las mas utilizadas actualmente. 

Heroku es una muy buena opción ya que tambien ayuda a mantener aspectos de seguridad de nuestras aplicaciones, algo que es fundamental hoy en dia, tambien nos brinda la flexibilidad de manejar algunas operaciones por medio de comando gracias a HEROKU CLI.

Otra ventaja bastante relevante de Heroku es que puedes administrar, la base de datos, servidores y la seguridad en una sola plataforma. Todas las caracteristicas que hemos visto hasta ahora estan muy bien, pero tambien existen mas opciones de plataformas en las cuales podemos desplegar nuestras aplicaciones como: Vercel y Render, a continuación comparativa entre Heroku, Vercel y Render.

|     |Heroku|Vercel|Render|
|-----|------|------|------|
|**Costo**|de pago $|gratuita|gratuita|
|**Lenguajes**|Node, Ruby, Java, Clojure, Scala, Go, Python, PHP|Node, Go, Python, Ruby|Node, Python, Ruby, Go, Rust, Elixir|
|**Características**|Automatización de aplicaciones, ejecuta las aplicaciones a través de sus contenedores virtuales, ofrece varias características de seguridad, incluyendo SSL yautenticación|Despliegue de sitios estáticos, entorno de desarrollo integrado, despliegue con GitLab, GitHub y Bitbucket,    |Despliegue de aplicaciones web, servicios privados, bases de datos, despliegue desde repositorios|

Finalmente el uso de una plataforma u otra depende de la necesidad del proyecto en el cual se trabaja y de la preferencia del desarrollador.

# Redux

Redux es una libreria de codigo abierto de JavaScript y se utiliza para la gestión de estados, fue creada para el desarrollo de aplicaciones en React.js pero tambien puede ser usada con muchos frameworks y hasta con JavaScript puro.

## Beneficios de Redux

* Facilita el control de estados de nuestra aplicación.
* Se utiliza mediante funciones que reciben el estado de la aplicación y la acción a realizar, a partir de allí devuelve un nuevo estado.
* Podemos controlar en que orden se ejecutan las funciones puras.
* Podemos mantener un solo Reducer(función) para toda nuestra aplicación.
* Ayuda a tener disposición eficiente de los datos en la vista.
* Mantiene los datos facilmente accesibles gracias al Store.

Lo utilizaría en una aplicación grande y compleja, donde tenga cierto volumen de datos, ya que con Redux se puede tener un mejor control de los datos, haciendo uso de los estados,en este caso la aplicación estará mejor estructura haciendo uso de Redux y si necesitará realizar cambios en el futuro, va a ser mucho más sencillo realizarlo, dandole escalablilidad y matenibilidad a la aplicación.

## Posibles problemas

* Si no se utiliza como debe ser puede dar problemas de rendimiento a la aplicación, ya que todos los datos se manejan en un solo almacen (Store).
* Codigo repetitivo en algunas ocaciones y puede llevar a errores de codificación.

# HOC

HOC (Higher Order Component) componente de orden superior, es una tecnica que sirve para reutilizar codigo sin tener que duplicar un componente simplemente utilizamos la parte del componente que necesitamos y añadimos mas funcionalidades al actual; ayuda a que el codigo sea mucho mas facil de mantener y más limpio.

## Ejemplo

Aplicación donde necesito autenticación y para tener acceso a varias paginas de la aplicación se debe estar autenticado, se podria crear un HOC para la autenticación y luego utilizar en los diferentes componentes que necesite reutilizando la logica.

`function withAuthentication(WrappedComponent) {`
 
 `return class extends React.Component {`
   
 `componentDidMount() {`
     
 `if (!this.props.isAuthenticated) {`
      
  `this.props.history.push('/login');`
    
  `}`
   
 `}`
   
 `render() {`
    
  `return <WrappedComponent {...this.props} />`
  
  `}`
 
 `}`

`}`

`const AuthenticatedComponent = withAuthentication(MyComponent);`










