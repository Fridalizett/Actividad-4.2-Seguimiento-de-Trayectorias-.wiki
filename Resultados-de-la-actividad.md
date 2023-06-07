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


    b) x =t−3sen(t), y = 4−3cos(t)
``` MATLAB
```

    c) x =3cos(t)−cos(3t), y = 4sin(3t)
``` MATLAB
```

    d) x = cos(t) + 1/2cos(7t) + 1/3sen(17t), y = sen(t) + 1/2sen(7t) + 1/3cos(17t)
``` MATLAB
```

    e) x =17cos(t)+7cos(17+7t), y = 17sen(t) −7sen(17+7t), t ∈ [0,2π]
``` MATLAB
```

    f) x =2cos(t), y = 2sen(t)
``` MATLAB
```

    g) x =5t−4sen(t), y = 5t−4cos(t)
``` MATLAB
```

    h) x =4cos(t)+cos(4t), y = 4sen(t) −sen(4t)
``` MATLAB
```

