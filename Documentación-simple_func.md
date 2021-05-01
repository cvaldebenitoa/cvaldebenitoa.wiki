# simple_func

***
Función que recibe como parámetro una fecha de cumpleaños en formato string  y retorna los días que faltan para el cumpleaños en formato integer, sin considerar el día actual y tampoco el día de cumpleaños.

# Formato parametros entrada

***
* %DD%MM%AAAA
* %DD%MM%AAA
* %DD%MM%AA
* %DD%MM%A
* %D%M%AAAA
* %D%M%AAA
* %D%M%AA
* %D%M%A
# Dependencias

***
Librería Python
`import datetime`

# Ejemplo

***
`simple_func("15/05/1985")`
`Su cumpleaños es en May`
`13`

# Código fuente

***
`def simple_func(fecha: str ) -> int:`
  `day, month, year = fecha.split("/")`
  `today = datetime.datetime.today()`
  `bday = datetime.datetime.strptime(f"{day}/{month}/{today.year}", '%d/%m/%Y')`
  `print(f"Su cumpleaños es en {bday.strftime('%B')}")`
  `return (bday - today).days`




