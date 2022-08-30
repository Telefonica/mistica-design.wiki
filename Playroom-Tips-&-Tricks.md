# Índice
**Básicos**
- Elementos de un componente
- Box, Stack & Inline

**Lógicas**
- Según el tamaño de pantalla
- Según la marca
- Según el tema (light & dark mode)

---
# Básicos
## Box, Stack & Inline
Estos son los tres componentes fundamentales que tienes que conocer para distribuir elementos con Mística.

### Box
Como su nombre indica, hace de caja. Podrás añadir espacio alrededor de todo lo que metas dentro.

[Ejemplo de Box →](https://ibit.ly/Zmoz)

### Stack
Apila elementos verticalmente y le puedes dar el espacio que necesites (el autolayout con la flechita hacia abajo de Figma sería el ejemplo perfecto).

[Ejemplo de Stack →](https://cutt.ly/uX6jg65)

### Inline
Igual que el `stack`, apila elementos pero horizontalmente.

[Ejemplo de Inline →](https://cutt.ly/zX6jp0p)

[Ejemplo de Inline con otro tipo de espaciado →](https://cutt.ly/WX6jHcc)

# Lógicas
## Screen size
Puedes decidir tener propiedades diferentes por tipología de pantalla.

`isDesktopOrBigger` `isMobile` `isTablet` `isTabletOrBigger` `isTabletOrSmaller` `isDesktopOrBigger`

[+ info](https://mistica-web.vercel.app/?path=/story/hooks-usescreensize--use-screen-size)

De esta manera puedo decir que en tamaños desktop exista un espacio de 32 y en el resto de 16.
También puedo mostrar un texto (o cualquier cosa) diferente según el tamaño de pantalla.

[Ejemplo por screen size →](https://ibit.ly/_6o6)

## Brand
Puedes mostrar decisiones según la marca a la que esté aplicando.

Por ejemplo, puedo hacer que un tipo de ilustración diferente se muestre según la marca a la que aplique.

[Ejemplo por marca → ](https://ibit.ly/WdMQ)

