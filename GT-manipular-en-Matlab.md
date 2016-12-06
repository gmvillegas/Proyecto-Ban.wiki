
1) gt=Load('file.tiff') //file el nombre que usaste
2) min(min(gt)) //deberia salir 0
3) max(max(gt)) // deberia salir 11
4) figure,imagesc(gt); //si pasas el mouse sobre cualquier punto sale un numero entero==clase
 
Para ver la imagen de una clase
 
5) figure,imshow(gt==NUMERO DE CLASE)
 
Revisar bien los ids de cada clase.
6) Grabar la variable gt en un archivo MAT. save(gt.mat, gt)
 
IMPORTANTE= Si quieres manipular los pixeles de dos clases (unirlos) hay dos formas
 
1) La fácil, en matlab colocas a los pixeles de la clase a cambiar el valor de la clase que te interesa.
 
gt(gt==Valor de clase original)=Valor de clase que quieres unir; ej
 
gt(gt==1)=2; Ahora ya la clase 1 no existe y hay más pixeles de la clase 2. Ya no hay 11 sino 10 clases. Si haces
 
find(gt==1)
 
no obtienes datos.
 
Debes tener cuidado al realizar este procedimiento ya que los ids de las clases no son secuenciales
 
2) La otra que creo es la mas segura, abrir el archivo XFC den GIMP, hacer MERGE_DOWN entre LAYERS. Y Repetir los pasos para generar el tiff. La ventaja es que los ids de clases son secuenciales y no hay que modificar el codigo de matlab.
 