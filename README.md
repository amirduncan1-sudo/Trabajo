Codigo que se cambio en .js
// 2. Dibujar el fondo del letrero (Fijo)
    ctx.fillStyle = '#2e1065'; //CAMBIO POR COLOR
    ctx.fillRect(10, 10, 380, 60);

   3. Dibujar el marco brillante interno (Fijo)
    ctx.strokeStyle = '#22c55e';  //CAMBIO POR COLOR
    ctx.lineWidth = 4;
    ctx.strokeRect(15, 15, 370, 40);

  Codigo que se cambio en html:
                     <div class="categoria">
                <h2> Hogar y Variedades </h2>
                <div class="lista-productos">
                    <!-- El producto de referencia -->
                    <button class="btn-producto" onclick="mostrarDetalle('Encendedor', '$1', 'Encendedor de cocina recargable.')">Encendedor</button>
                    <!-- MODIFICACIÓN DEL EJERCICIO 3: Tu nuevo producto -->
                    <button class="btn-producto" onclick="mostrarDetalle('Sartén Antiadherente', '$15', 'Sartén de teflón de 24cm, no se pega nada.')">Sartén Antiadherente</button>
                </div>
            </div>

                    <script src="scrips.js"></script>
<aside class="panel-info">
            <h2>Detalle del Producto</h2>
            <div id="vista-previa">
                <p>Selecciona un producto para ver sus detalles.</p>
            </div>
        </aside>
        </main>

                    </body> 
</html>
