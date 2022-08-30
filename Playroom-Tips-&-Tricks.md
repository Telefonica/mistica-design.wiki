[Ir a Playroom →](https://mistica-web.vercel.app/playroom)

---

# Índice
**Básicos**
- ~Elementos de un componente~
- Box, Stack & Inline
- ~Composiciones de página con Box, Stack & Inline~
- ~Responsive layout~

**Lógicas**
- Según el tamaño de pantalla
- Según la marca
- ~Según el tema (light & dark mode)~

---
# Básicos
## Box, Stack & Inline
Estos son los tres componentes fundamentales que tienes que conocer para distribuir elementos con Mística.

### Box
Como su nombre indica, hace de caja. Podrás añadir espacio alrededor de todo lo que metas dentro.

[Ejemplo de Box →](https://ibit.ly/Zmoz)

### Stack
Apila elementos verticalmente y le puedes dar el espacio que necesites (el autolayout con la flechita hacia abajo de Figma sería el ejemplo perfecto).

[Ejemplo de Stack →](https://mistica-web.vercel.app/playroom#?code=N4Igxg9gJgpiBcJgHoBUACAjAOnQUQBt0AeABQIEMwYALCA2AJ3WQD50YBndAVwDt0kALYAHCHxh8ALjHQiKjCnMY8YAIwrdUyAL4AdPigwAmXKRXqlSsBSFqAlgvQEI3TADZ0sdJ3nUvMEScUlQA1nIKSpIyfEzoAI48AJfoEGA8jIyy2vp8xADKIWDhvlQwALzAHjqsBugk5GV0DDDMbHUNlNTNce15yIVhtXwgADQgUjQwQlwIANogAEKUPGMgALIQAG72wQprAPLGawAqgTAAZuL2NmsAavZbECAAuuMA7vZQk5zzAMzuAAMLx0QA)

### Inline
Igual que el `stack`, apila elementos pero horizontalmente.

[Ejemplo de Inline →](https://mistica-web.vercel.app/playroom#?code=N4Igxg9gJgpiBcJgHoBUACAjAOnQUQBt0AeABQIEMwYALCA2AJ3WQD50YBndAVwDt0kALYAHCHxh8ALjHQiKjCnMY8YAIwrdUyAL4AdPigwAmXKRXqlSsBSFqAlgvQEI3TADZ0sdJ3nUvMET2fATBsvKKHNKSTOgAjjwAl%2BgQYDyMjLLa%2BnzEAJIhYT5%2BMAC8wB46rAboJORUtPSxbDV1lNR0DDDMLbnIBaES1XwgADQgUjQwQlwIANogALIQAG72nFIKIAC64wDu9lCTnPMAzO4ADNs6QA)

[Ejemplo de Inline con otro tipo de espaciado →](https://mistica-web.vercel.app/playroom#?code=N4Igxg9gJgpiBcJgHoBUACAjAOnQUQBt0AeABQIEMwYALCA2AJ3WQD50YBndAVwDt0kALYAHCHxh8ALjHQiKjCnMY8YAIwrdUyAL4AdPigwAmXKRXqlSsBSFqAlgvQEI3TADZ0sdJ3nUvMET2fATBsvKKHNKSTOgAjjwAl%2BgQYDyMjLLa%2BnzEAJIhYT5%2BMAC8wB46rAboJORUtPSxbDV1lNR0DDDMLbnIBaES1XwGRugAzLgAgkGFEs7hqrDcsGD2zAmynOEKsi7cgTBCklKuguLoeiC%2BDQC0ajBSAO4wklcBzkqc9gDmPPYnWRCCgSSIACkC51E4kBAQe6BkoN4AhBYDo6AAZvYAFYQACU6GyBnycy2JVKVwez1eIxAw1qZHajS6zCe9igUho5UwAAYeToWPS2g1OrE2RyuRU%2BQLesR%2BqThiTBmSGhSQAoIPwoFchYyRU1uuhxZzudLBa09R0Daz2SapfzzX0BmFFc75jdqGqYAA3SQEACeOot9StLKNtslvIdvQZIeZYojpujivlyuGIAANCBOUcuAgANogACyEG99k4UgUIAAulnjTROAXxu4edWdEA)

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

