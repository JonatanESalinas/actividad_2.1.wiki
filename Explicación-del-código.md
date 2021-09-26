Este código recorre una imagen .bpm y crea una imagen a escala de grises a partir de la original. Además, se obtienen los valores de cada canal (RGB) de cada pixel, y se guarda en un arreglo la frecuencia de cada valor de 0 a 255 en cada canal de la imagen, y en el único canal de la imagen en escala de grises. Los valores de los arreglos se imprimen en un archivo de texto, y luego dichos valores se ocupan para construir el histograma de cada canal de la imagen, además del histograma de la imagen a escala de grises.

Primero, se incluyen los encabezados necesarios, y se crea un puntero para abrir un archivo posteriormente:
```c
#include <stdio.h>
#include <stdlib.h>

FILE * fptr;
```
Luego se declara una función que será de ayuda para inicializar en cero los arreglos donde se guardarán las frecuencias de cada valor para cada canal de la imagen:
```c
void iniciaArreglos(int mi_array[]){
    for(int i=0; i<256; i++){
        mi_array[i] = 0;
    }
}
```
Ahora, se abrirán dos archivos: La imagen que se usará para obtener su histograma y la imagen nueva a escala de grises obtenida a partir de la anterior. Se declaran además algunas variables útiles para almacenar valores más adelante:
```c
int main()
{
    FILE *image, *outputImage, *lecturas;
    image = fopen("rocallosas.bmp","rb");          //Imagen original a transformar
    outputImage = fopen("rocallosas_prueba.bmp","wb");    //Imagen transformada
    long ancho;
    long alto;
    unsigned char r, g, b;               //Pixel
    unsigned char* ptr;
```
Después, se declara un arreglo de 54 espacios, donde se guardará el encabezado de la imagen original. Ese mismo encabezado se copiará a la nueva imagen en escala de grises.
```c
    unsigned char xx[54];
    int cuenta = 0;
    for(int i=0; i<54; i++) {
      xx[i] = fgetc(image);
      fputc(xx[i], outputImage);   //Copia cabecera a nueva imagen
    }
```
Ahora, únicamente para visualización, se obtiene el valor de ancho y alto de la imagen, y se imprimen los valores en la terminal:
```c
    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    printf("largo img %li\n",alto);
    printf("ancho img %li\n",ancho);
    }
```
Ahora bien, se inicializan los arreglos donde serán almacenadas las frecuencias de cada valor de cada canal de la imagen RGB, y el arreglo para el canal de escala de grises:
```c
    int valor_R[255];
    iniciaArreglos(valor_R);
    int valor_G[255];
    iniciaArreglos(valor_G);
    int valor_B[255];
    iniciaArreglos(valor_B);
    int valor_gris[255];
    iniciaArreglos(valor_gris);
```
Ahora, se va a recorrer la imagen y se van a obtener los valores B,G,R de cada pixel. En este while, se va aumentando la frecuencia respectiva de cada valor en cada canal. Las frecuencias se van guardando en cada uno de los arreglos. Lo mismo se hace con la imagen transformada a escala de grises. Al ir haciendo la conversión con base en la ponderación, se guarda la frecuencia de cada valor del canal único:
```c
    while(!feof(image)){                                  
       b = fgetc(image);
       g = fgetc(image);
       r = fgetc(image);

       valor_R[r] = valor_R[r] + 1;
       valor_G[g] = valor_G[g] + 1;
       valor_B[b] = valor_B[b] + 1;

       unsigned char pixel = 0.21*r+0.72*g+0.07*b;

       valor_gris[pixel] = valor_gris[pixel] + 1;

       fputc(pixel, outputImage);
       fputc(pixel, outputImage);
       fputc(pixel, outputImage);
    }
```
Finalmente, se cierran las dos imágenes, se abre un nuevo archivo de texto y ahí se escriben todos los valores de cada uno de los arreglos:
```c
    fclose(image);
    fclose(outputImage);

    //Escribir datos de arreglo en txt:
    fptr=fopen("datos_histograma.txt","w");

    for(int i=0; i<256; i++){
        fprintf(fptr, "%d\t %d\t %d\t  %d\t\n", valor_R[i], valor_G[i], valor_B[i], valor_gris[i]);
    }

    fclose(fptr);
    return 0;
}
```
Cuando se ejecuta el programa, se imprime el ancho y alto de la imagen en la terminal:

![image](https://user-images.githubusercontent.com/38736789/134826074-797990f7-1942-4019-8460-ebca1d547008.png)

Ahora bien, con el código anterior, se genera un archivo llamado `datos_histograma.txt` en donde se han guardado los valores que serán usados para construir el histograma de cada canal de la imagen a color, y el histograma del canal de la imagen a escala de grises. La imagen original es una fotografía de las montañas Rocallosas en Canadá:

![rocallosas](https://user-images.githubusercontent.com/38736789/134825888-d78c58ae-7206-4e52-8530-2cadc0ecdb67.png)

Esta es la imagen a escala de grises generada con el código anterior:

![rocallosas_prueba](https://user-images.githubusercontent.com/38736789/134825891-eb9138f8-6a90-4d72-ad73-6395c6c56056.png)

Se usó Excel para construir las gráficas de los histogramas, que se presentan a continuación:

![image](https://user-images.githubusercontent.com/38736789/134825921-911f3362-2ae4-43bb-b209-27b1ce57acf6.png)

![image](https://user-images.githubusercontent.com/38736789/134825926-18f9cda9-e328-4f7d-b224-400c58e9c1a6.png)

![image](https://user-images.githubusercontent.com/38736789/134825933-77d3a058-e23f-4c8c-b234-85d32debe02b.png)

![image](https://user-images.githubusercontent.com/38736789/134825934-2118a52a-e29e-4648-855f-b594fbf37a12.png)
