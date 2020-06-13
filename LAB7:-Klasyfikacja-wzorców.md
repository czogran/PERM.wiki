## Segmentowanie obrazu
W celu pozyskania danych testowych w pierwszym kroku została nałożona maska na rysunek z kostkami. W następnym kroku został odfiltrowane tło kostek. W rezultacie został uzyskany obrazek z samymi cyframi.
 ![](https://github.com/czogran/PERM/blob/master/PROJECT6/segmented_image/segmented_data.png)

## Pozyskanie cech
W następnym kroku został wycięty przykład dla każdego ze znaków i wyznaczone dla niego cechy HOG. Przykłady poniżej:
![](https://github.com/czogran/PERM/blob/master/PROJECT6/HOG_images/hog%2B.jpg)
![](https://github.com/czogran/PERM/blob/master/PROJECT6/HOG_images/hog1.jpg)
![](https://github.com/czogran/PERM/blob/master/PROJECT6/HOG_images/hog4.jpg)

## Podanie na klasyfikator
Po pozyskaniu cech HOG, zostały one podane na klasyfikator. A wartości przewidywane rezultaty były testowane za pomocą funkcji **predict**