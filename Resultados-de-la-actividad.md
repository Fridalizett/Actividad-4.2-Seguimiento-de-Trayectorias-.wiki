# Actividad 4.2 (Seguimiento de Trayectorias)

## Implementar el código requerido para generar el seguimiento de las siguientes trayectorias con un robot tipo diferencial:
 

    a) x =2cos(0.2*t), y = 2sen(0.4*t)

``` MATLAB
% TRAYECTORIA DESEADA
hxd = 2*cos(0.2*t);
hyd = 2*sin(0.4*t);

% Matriz de Ganancias
    K=[3 0;...
       0 20];
```
![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/f01595a2-9abe-4ff5-a387-87fc7d0642b7)

![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/924e95c4-3cbc-4319-9095-ed528e17af3c)

En esta trayectoria se observa como en cada vuelta se ajusta cada vez un poco más, probablemente con una frecuencia de muestreo más baja se ajustaría de mejor manera a la referencia.


    b) x =t−3sen(t), y = 4−3cos(t)
``` MATLAB
% TRAYECTORIA DESEADA
hxd = t-3*sin(t)
hyd = 4-3*cos(t)

% Matriz de Ganancias
    K=[5.2 0;...
       0 5];
```
![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/28f5cfcb-f033-45dd-9d7d-1c9b097e4012)

![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/244dda53-3666-4803-9188-bfe376de60f1)


    c) x =3cos(t)−cos(3t), y = 4sin(3t)
``` MATLAB
%1 TIEMPO %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
tf=10;             % Tiempo de simulación en segundos (s)
ts=0.03;            % Tiempo de muestreo en segundos (s)
t=0:ts:tf;         % Vector de tiempo
N= length(t);      % Muestras

% TRAYECTORIA DESEADA
hxd = 3*cos(t)-cos(3*t);
hyd = 4*sin(3*t);

% Matriz de Ganancias
  K=[6 0;...
       0 6];
```
![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/a77a3eea-7242-44c7-8fe1-29256a6c6da4)

![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/e16e335b-00f8-412f-9d52-681b82c7bff3)

    d) x = cos(t) + 1/2cos(7t) + 1/3sen(17t), y = sen(t) + 1/2sen(7t) + 1/3cos(17t)
``` MATLAB
%1 TIEMPO %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
tf=10;             % Tiempo de simulación en segundos (s)
ts=0.05;            % Tiempo de muestreo en segundos (s)
t=0:ts:tf;         % Vector de tiempo
N= length(t);      % Muestras
% TRAYECTORIA DESEADA
hxd = cos(t) + 1/2*cos(7*t) + 1/3*sin(17*t);
hyd = sin(t) + 1/2*sin(7*t) + 1/3*cos(17*t);
% Matriz de Ganancias
K=[6 0;...
       0 7];
```
![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/7c56fb80-0f32-49e3-9f72-b79e3ebc35a2)

![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/4dd14618-fd4f-4f41-9d95-bb5b1c738a30)

    e) x =17cos(t)+7cos(17+7t), y = 17sen(t) −7sen(17+7t), t ∈ [0,2π]
``` MATLAB
%1 TIEMPO %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
tf=10;             % Tiempo de simulación en segundos (s)
ts=0.01;            % Tiempo de muestreo en segundos (s)
t=0:ts:tf;         % Vector de tiempo
N= length(t);      % Muestras
% TRAYECTORIA DESEADA
hxd = 17*cos(t)+7*cos(17+7*t);
hyd = 17*sin(t)-7*sin(17+7*t);
% Matriz de Ganancias
K=[15 0;...
   0 15];
```
![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/71ec8fde-f1bd-47a6-b726-a9e5d40d1eb7)

![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/fc62744d-79d9-4023-b79b-2cf6733c2f96)

    f) x =2cos(t), y = 2sen(t)
``` MATLAB
%1 TIEMPO %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
tf=10;             % Tiempo de simulación en segundos (s)
ts=0.03;            % Tiempo de muestreo en segundos (s)
t=0:ts:tf;         % Vector de tiempo
N= length(t);      % Muestras
% TRAYECTORIA DESEADA
hxd = 2*cos(t);
hyd = 2*sin(t);
% Matriz de Ganancias
 K=[5 0;...
     0 8];
```
![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/6d31592a-1285-4e49-97c5-a011961989fb)

![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/51a10fb5-0881-4949-b6a2-a94b88e09e17)

    g) x =5t−4sen(t), y = 5t−4cos(t)
``` MATLAB
%1 TIEMPO %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
tf=10;             % Tiempo de simulación en segundos (s)
ts=0.03;            % Tiempo de muestreo en segundos (s)
t=0:ts:tf;         % Vector de tiempo
N= length(t);      % Muestras
% TRAYECTORIA DESEADA
hxd = 5*t-4*sin(t);
hyd = 5*t-4*cos(t);
% Matriz de Ganancias
    K=[10 0;...
       0 20];
```
![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/d3f92728-0051-47d9-9c06-59bffa867236)

![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/19ee38a1-cfe1-40da-94ef-aa49f8bc6c2d)

    h) x =4cos(t)+cos(4t), y = 4sen(t) −sen(4t)
``` MATLAB
%1 TIEMPO %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
tf=10;             % Tiempo de simulación en segundos (s)
ts=0.005;            % Tiempo de muestreo en segundos (s)
t=0:ts:tf;         % Vector de tiempo
N= length(t);      % Muestras
% TRAYECTORIA DESEADA
hxd = 4*cos(t)+cos(4*t);
hyd = 4*sin(t) -sin(4*t);
% Matriz de Ganancias
    K=[70 0;...
       0 90];
```
![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/fd597933-b713-4f1d-b5b0-653afa9ac903)

![image](https://github.com/Fridalizett/Actividad-4.2-Seguimiento-de-Trayectorias-/assets/100945720/0e2e1b79-0665-4d6c-b0df-2bdc44d48c7a)

Para ésta trayectoria en particular se presentan muchas oscilaciones por el tipo de giros que se generan. Unas ganancias grandes hacen que se ajuste mejor el modelo, sin embargo debido a ello se requiere una frecuencia de muestreo mucho más baja.


El comportamiento para cada una de las trayectorias es diferente ya que cada una requiere su ajuste en particular, ya que por ejemplo teniendo las mismas ganancias una trayectoria u otra puede generar mas oscilaciones, o cambiar la velocidad en la que hace el recorrido. Cada trayectoria se puede ajustar tanto como uno desee, ya que se pueden ir haciendo diferentes pruebas variando los valores conforme a lo que necesitemos. En aplicaciones más específicas como en robots industriales por ejemplo, se puede trabajar un control mucho más exacto y preciso realizando las pruebas pertinentes.