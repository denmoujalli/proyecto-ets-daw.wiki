En este diagrama podemos observar todos los comportamientos que puede realizar los diferentes tipos de usuarios dentro de la aplicación.

![diagrama-casos-uso](https://github.com/denmoujalli/proyecto-ets-daw/blob/main/img/diagrama-casos-usos.png)

## Actores 
  | Actor  | Cliente |
  | ------------- | ------------- |
  | Descripción  | Cliente que hace uso de la aplicación |
  | Características  | Solo puede realizar funciones comunes de la aplicación |
  | Relaciones  | Con actor Premium  |
  | Referencias  | Buscar productos  |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |
  
  | Actor  | Premium |
  | ------------- | ------------- |
  | Descripción  | Cliente que hace uso de la aplicación con categoría premium |
  | Características  | Puede realizar funciones comunes de la aplicación, además de las reservadas para clientes Premium  |
  | Relaciones  | Con actor cliente  |
  | Referencias  | Buscar productos y acceder ofertas  |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |

  | Actor  | Establecimiento |
  | ------------- | ------------- |
  | Descripción  | Centro de ventas o supermercado que oferta desde nuestra aplicación |
  | Características  |  |
  | Relaciones  |  |
  | Referencias  | Ofertar productos y publicar ofertas  |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |

  | Actor  | GPS |
  | ------------- | ------------- |
  | Descripción  | Sistema encargado de realizar las funciones de localización |
  | Características  |  |
  | Relaciones  |  |
  | Referencias  | Localizar centro |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |

  ## Casos de uso
  | Caso de uso  | Buscar productos |
  | ------------- | ------------- |
  | Fuentes  | Documento sobre proyecto Price Tracker |
  | Actor  | Cliente y Premium |
  | Descripción  | Tanto cliente común, como Premium, podrá realizar búsquedas de productos desde la aplicación |
  | Flujo básico  | Los clientes se identificarán y posteriormente, tendrán la capacidad de buscar productos que se encuentren disponibles |
  | Pre-condiciones  | Realizar la identificación |
  | Post-condiciones  |   |
  | Requerimientos  |   |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |

  | Caso de uso  | Acceder ofertas |
  | ------------- | ------------- |
  | Fuentes  | Documento sobre proyecto Price Tracker |
  | Actor  | Premium |
  | Descripción  | Los clientes Premium, podrán acceder a ofertas especiales, solo disponibles para aquellos que pertenezcan a esta membresía |
  | Flujo básico  | Los clientes deberán suscribirse para pasar a ser usuarios Premium y, en ese momento, podrán acceder a ofertas que solo serán canjeables por estos |
  | Pre-condiciones  | Realizar la identificación |
  | Post-condiciones  | Acumular puntos cuando se acceden a las ofertas especiales |
  | Requerimientos  | Haber pagado la suscripción de clientes Premium |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |

  | Caso de uso  | Acumular puntos |
  | ------------- | ------------- |
  | Fuentes  | Documento sobre proyecto Price Tracker |
  | Actor  | Premium |
  | Descripción  | Los clientes Premium acumularán puntos cuando hagan uso de las ofertas especiales |
  | Flujo básico  | Los clientes deberán suscribirse para pasar a ser usuarios Premium, entonces podrán acceder a ofertas especiales y, al acceder a estas, acumularán puntos que más adelante podrán canjear por mejores ofertas |
  | Pre-condiciones  | Realizar la identificación y hacer uso de ofertas especiales |
  | Post-condiciones  | |
  | Requerimientos  | Haber pagado la suscripción de clientes Premium |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |

  | Caso de uso  | Ofertar productos |
  | ------------- | ------------- |
  | Fuentes  | Documento sobre proyecto Price Tracker |
  | Actor  | Establecimiento |
  | Descripción  | Los establecimientos ofertarán productos desde la aplicación a disposición de los clientes |
  | Flujo básico  | Los supermercados o puntos de venta se identificarán como tal en la aplicación y a continuación, publicarán productos que oferten |
  | Pre-condiciones  | Realizar la identificación |
  | Post-condiciones  | |
  | Requerimientos  |  |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |

  | Caso de uso  | Publicar ofertas |
  | ------------- | ------------- |
  | Fuentes  | Documento sobre proyecto Price Tracker |
  | Actor  | Establecimiento |
  | Descripción  | Los establecimientos publicarán ofertas desde la aplicación a disposición de los clientes |
  | Flujo básico  | Los supermercados o puntos de venta se identificarán como tal en la aplicación y a continuación, publicarán ofertas especiales en los productos que disponen |
  | Pre-condiciones  | Realizar la identificación |
  | Post-condiciones  | |
  | Requerimientos  |  |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |

  | Caso de uso  | Localizar centro |
  | ------------- | ------------- |
  | Fuentes  | Documento sobre proyecto Price Tracker |
  | Actor  | GPS |
  | Descripción  | El GPS se encargará de localizar los centros que disponen de los productos buscados por el cliente |
  | Flujo básico  | Un cliente buscará algún producto u oferta que le interese, y este sistema se encargará de mostrarle en qué centros puede encontrarlos |
  | Pre-condiciones  | |
  | Post-condiciones  | |
  | Requerimientos  |  |
  | Notas  |   |
  | Autor | Kevin Ruiz Díaz y Denisse Moujalli Totesaut |
  | Fecha  | 15/03/2022  |