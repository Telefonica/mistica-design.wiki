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

**Box**
Como su nombre indica, hace de caja. Podrás añadir espacio alrededor de todo lo que metas dentro.

**Stack**
Apila elementos verticalmente y le puedes dar el espacio que necesites (el autolayout con la flechita hacia abajo de Figma sería el ejemplo perfecto).

**Inline**
Igual que el `stack`, apila elementos pero horizontalmente.


# Lógicas
## Screen size
Puedes decidir tener propiedades diferentes por tipología de pantalla.

`isDesktopOrBigger` `isMobile` `isTablet` `isTabletOrBigger` `isTabletOrSmaller` `isDesktopOrBigger`

[+ info](https://mistica-web.vercel.app/?path=/story/hooks-usescreensize--use-screen-size)

De esta manera puedo decir que en tamaños desktop exista un espacio de 32 y en el resto de 16.
También puedo mostrar un texto (o cualquier cosa) diferente según el tamaño de pantalla.

[Ejemplo →](https://mistica-web.vercel.app/playroom#?code=N4Igxg9gJgpiBcJgHoBUACAIjAdgFwCcJ1Z0BXHdABwEMooBLHAc3VWQF8AdHAHgCEIAD2p1GLALzAGAZ2wyA1nghUA8gX4NmzGAXQB%2BdABYADOnjoAjADYOAPh7p0vAAoAbGmBgALCG9h6yA58yIJCwTwoGADKEABGBDDklJAAtlQQOLh4SWBkNG4AjmQMujRsnJGy8koq6praugbOACowQngAzHY1ylS8yG0d3eat7V12ALLxDG4wA0MT3Dg8IAA0IHjeMKkwMggA2iDTAG6yeDQEIAC6GwDuDFBb%2B-AHndYma5YmAExG1xwgA)

## Brand
Puedes mostrar decisiones según la marca a la que esté aplicando.

Por ejemplo, puedo hacer que un tipo de ilustración diferente se muestre según la marca a la que aplique.

[Ejemplo → ](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AhCAPABABwIZSgEsA7AcwF5gBGANgF8A+AHWM0yQGUAXXMAa0wBnPGBiVajFmzace-ISLHAALJNbSZAFRjouAJgaaAFjAC2MTMVzn4mYFxPmAdIL4kActZh0kAem26BlIa7AH6DACSgpgOhNEOZhYAshAAbnE8AE4A-HYJzq4eXj7+OuHBMr7cvHzM6jIRprikMBXSAO6EUA7kTCBUAAwDAKR9bWy4wjBgXABKuFyEEL39NPAAnGP10oKZYJTj0vkwLm7EnuaY5NeYfSnpgllbISG5fUZcXNiC8L6+AK7YAA2EHwTk6bnMRFwTggmVIvghhGwMGhvkgplMEGIgl8Dn+pgARr4AKyksn3DK4TIAfTiEC4AE8UTS9AM2S5Ugi9GzsOgALSUx7UumCBnMmCs9kDTmkJzYMjPF7SWzvT7fX6+Iy4IGEmCZKCEyaLbFODG+QSELgwXGwABmuH+QK4vjthCBNotTI9uKhhAJvmw-0JQMIYF8bKoAHZ+QMo74AGqEVIQfnaD127Fh3D8lCZXAAL3d-IAMhBSBB5WRslaIHxyIR0OtUgnMu4AMxKjR0Nq+OqVar8Op+NDoOogAA0IGOCBAQqyIDoQA)

