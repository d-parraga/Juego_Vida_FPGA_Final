JUEGO DE LA VIDA EN FPGA - PROYECTO FINAL


INTEGRANTES

	Daniel Santiago Párraga Anguiano
	Jonathan Gamaliel Corona Silva
	Carlos Samuel Martinez Medrano
	Diego Moreno Ojeda


VIDEO

    https://youtu.be/0Mv7WkpkGUY

REPOSITORIO
	
	https://github.com/d-parraga/Juego_Vida_FPGA_Final.


CAMBIO 1 - GLIDER NUEVO

    ¿QUÉ SE PIDIO?

        Agregar un glider al patron inicial que se carga con KEY1.

    ¿DÓNDE?

        life_core.vhd, constante GLIDER y funcion init_grid.

    ANTES Y DESPUÉS

        Nuevo, debajo de ACORN:

            constant GLIDER : points_t := (
                (1,0),(2,1),(0,2),(1,2),(2,2));          -- .#. / ..# / ###

        En init_grid, despues de la linea del ACORN:

            g := place(g, GLIDER, COLS/2, ROWS*7/8);


    ¿QUÉ COORDENADAS TIENE Y DONDE SE COLOCO

        Sus 5 celdas son (1,0), (2,1), (0,2), (1,2) y (2,2). Es el featherweight spaceship. Se coloco en (COLS/2, ROWS*7/8), que en el tablero de 160x120 es la celda (80, 105).

    HACIA DONDE AVANZA Y QUE PASA EN UN BORDE

        Avanza en diagonal hacia abajo a la derecha cada 4 generaciones recupera su forma desplazado una celda en x y una en y (periodo 4, velocidad c/4). 
	Cuando sale por el borde de abajo reaparece arriba, y cuando sale por la derecha reaparece por la izquierda.

    ¿CÓMO SE COMPROBO?

        Al presionar KEY1 , el glider aparece abajo al centro y avanza en diagonal; unos segundos despues cruza el borde inferior y reaparece arriba.


CAMBIO 2 - TABLERO DE 160x120

    ¿QUÉ SE PIDIO?

        Reducir las celdas de 8x8 a 4x4 pixeles para que podamos tener cuatro veces más celdas en la misma pantalla de 640x480.

    ¿DÓNDE?

        game_of_life_top.vhd y life_core.vhd

    ANTES Y DESPUÉS

        constant COLS : positive := 160;     (antes 80)
        constant ROWS : positive := 120;     (antes 60)
        rd_row <= vcount / 4 when vcount < V_VISIBLE else 0;            (antes / 8)
        if x1(1 downto 0) = "11" or y1(1 downto 0) = "11" then          (antes "111")
        elsif row_data(to_integer(x1(9 downto 2)) mod COLS) = '1' then  (antes 9 downto 3)

    ¿POR QUE ES NECESARIO CADA CAMBIO?

        1. COLS := 160
            Con celdas de 4 pixeles caben 640/4 = 160 filas, y life_core crea 160 filas de registros.

        2. ROWS := 120
            Con celdas de 4 pixeles caben 480 / 4 = 120 filas, y life_core crea 120 filas de registros.

        3. vcount / 4
            Cada fila del tablero ahora ocupa 4 lineas de video.

        4. x1(9 downto 2)
            Quitar los 2 bits menos significativos de la posicion horizontal

        5. "11" en la rejilla
            La rejilla se dibuja en el ultimo pixel de cada celda, y en una celda de 4 pixeles, el ultimo es el 3, cuyos 2 bits bajos son 11.

    ¿POR QUE FUNCIONA?

        El tamaño de la pantalla no cambia, solo cuantos pixeles mide cada celda. Las divisiones entre 4 no generan problemas ya que solo es conectar otros bits.

    ¿CUANTOS CICLOS TARDA UNA GENERACION Y EL LLENADO ALEATORIO?

        Una generacion tarda 120 ciclos (antes 60), porque se calcula una fila
        completa por ciclo y hay 120 filas; a 25 MHz son 4.8 us.

        El llenado aleatorio tarda 19200 ciclos (antes 4800), porque el LFSR
        genera un bit por ciclo y hay 160 x 120 celdas; son 0.77 ms.

    CABEN EN EL BLANKING VERTICAL

        Si. El blanking dura 45 lineas x 800 ciclos = 36000 ciclos (1.44 ms).
        La generacion usa 120 ciclos (0.3 %) y el llenado aleatorio 19200
        (53 %), asi que ambos terminan antes de que empiece a dibujarse el
        siguiente cuadro.

    RECURSOS Y TIMING (REPORTES DE UTILIZACION Y DE TIMING DE VIVADO)

        80x60 (BASE)
            LUTs:7800       
            Registros:5400  
            WNS (ns): +28  

        160x120
            LUTs:29500       
            Registros: 20150 
            WNS (ns): +23  

    ¿POR QUE CRECEN LOS REGISTROS

        El tablero completo pasa de 80 x 60 = 4800 a 160 x 120 = 19200 bits. Ademas, prev_row, first_row, rand_row y rd_row_data tienen el ancho de una fila (COLS bits) y pasan de 320 a 640 bits en total. Eso suma unos 14700 registros mas. Las LUTs crecen porque next_row evalua 160 celdas en paralelo en lugar de 80 y porque los multiplexores que eligen una fila de entre 120 son masgrandes. Esas rutas mas largas reducen el margen de timing, pero el WNS sigue siendo positivo, asi que el diseño cumple a 25 MHz.

    ¿CÓMO SE COMPROBO?

        En el segundo  del video se ven las celdas mas pequeñas y cuatro veces mas celdas en pantalla.


CAMBIO 3 - COLORES

    ¿QUÉ SE PIDIO?

        Usar una paleta de colores propia para las celdas vivas, las celdas muertas y la rejilla.

    ¿DÓNDE?

        game_of_life_top.vhd, constantes COLOR_ALIVE, COLOR_DEAD y COLOR_GRID.

    ANTES Y DESPUÉS

        Antés:

            constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"30E060";
            constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"101418";
            constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"000000";

        Despues:

            constant COLOR_ALIVE : std_logic_vector(23 downto 0) := x"FFB000";  -- ambar
            constant COLOR_DEAD  : std_logic_vector(23 downto 0) := x"1A0B2E";  -- morado oscuro
            constant COLOR_GRID  : std_logic_vector(23 downto 0) := x"3D2466";  -- morado medio

    ¿POR QUE FUNCIONA

        El proceso de pixeles asigna una de estas tres constantes a la señal rgb segun la posicion y el estado de la celda. Como son constantes, cambiar su valor no agrega nada ni roduce problemas.

    ¿QUE VALORES ELIGIERON

        COLOR_ALIVE    x"FFB000"    Ambar
        COLOR_DEAD     x"1A0B2E"    Morado oscuro
        COLOR_GRID     x"3D2466"    Morado medio

    ¿QUE BITS VAN A CADA CANAL TMDS

        rgb(23 downto 16)
            Rojo, codificador enc_r, canal 2.

        rgb(15 downto 8)
            Verde, codificador enc_g, canal 1.

        rgb(7 downto 0)
            Azul, codificador enc_b, canal 0. Durante el blanking este canal
            tambien lleva hsync y vsync.

        Por ejemplo, en x"FFB000" el rojo vale FF (255), el verde B0 (176) y
        el azul 00 (0).

    ¿COMO SE COMPROBO

        En el segundo del video el monitor muestra la nueva paleta de colores de la rejilla


CAMBIO 4 - REGLA HIGHLIFE

    ¿QUÉ SE PIDIO?

        Cambiar la regla de Conway por HighLife, para que una celda muerta
        tambien nazca con 6 vecinas vivas.

    ¿DÓNDE?

        life_core.vhd, funcion next_row. Tambien se actualizo
        scripts/check_life.py, el modelo de referencia de la simulacion.

    ANTES Y DESPUÉS

        Antes (Conway B3/S23):

            if n = 3 or (n = 2 and cur(c) = '1') then

        Despues (HighLife B36/S23):

            if n = 3 or (n = 2 and cur(c) = '1') or (n = 6 and cur(c) = '0') then

    ¿QUE SIGNIFICA B36/S23

        B es de Birth e indica con cuantas vecinas vivas nace una celda muerta: 3 o 6. S de survival indica con cuantas sigue viva una celda viva: 2 o 3. En cualquier otro caso la celda queda muerta.

        En la condicion:

            n = 3
                Cubre B3 y S3.

            (n = 2 and cur(c) = '1')
                Cubre S2.

            (n = 6 and cur(c) = '0')
                Agrega B6. El cur(c) = '0' es necesario porque una celda viva
                con 6 vecinas debe morir, ya que 6 no esta en S23.

    ¿POR QUE FUNCIONA

        next_row evalua esta condicion para cada una de las 160 celdas de la fila , asi que el cambio solo agrega un comparador n = 6 yuna compuerta por celda. 

    ¿QUE DIFERENCIA VIERON CON EL LLENADO ALEATORIO

        Con KEY2, en HighLife el tablero se mantuvo mas poblado durante los primeros segundos que en Conway, porque el nacimiento con 6 vecinas crea celdas nuevas en las zonas densas. Despues de un tiempo, las dos reglas terminan en patrones fijos y osciladores pequeños.

    ¿COMO SE COMPROBO

        En el segundo del video se presiona KEY2 y se ve la -evolucion con HighLife.


CIERRE
	El problema más dificil creo que fue entender bien en qué partes había que realizar las modificaciones, realmente no hubo un problema en específico que hubiesemos tenido, lo que sí, como primero lo programamos y leugo  fuimos a probarlo solo fue tener fé que jalaría a la primera y sí jalo a la primera. Realmente en lo que nos trabamos fue en configurar el repo.
