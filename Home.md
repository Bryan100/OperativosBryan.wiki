public class Bodega{

	int cantidadArticuloTipo1;

	int cantidadArticuloTipo2;

	Semaforo tipo1Disponible = new Semaforo(0);
		
	Semaforo tipo2Disponible = new Semaforo(0);

	Semaforo mutex = new Semaforo(0);

	Semaforo volumenDisponible = new Semaforo(200);

    public Bodega(){
	
  		cantidadArticuloTipo1 =0;
  	
  		cantidadArticuloTipo2 =0;
    }
    


    public void descargarArticulo (int tipo) {

 	     if (tipo == 1){

       		volumenDisponible.P();  volumenDisponible.P();
        	volumenDisponible.P();  volumenDisponible.P();
          	volumenDisponible.P();  volumenDisponible.P();
           	volumenDisponible.P(); volumenDisponible.P();
            	volumenDisponible.P();  volumenDisponible.P();
            
        	mutex.P();
        	cantidadArticuloTipo1 = cantidadArticuloTipo1  + 1;
        	mutex.V();

		tipo1Disponible.V();
      		
		}


 	     if (tipo == 2){

       		volumenDisponible.P(); volumenDisponible.P();
        	volumenDisponible.P(); volumenDisponible.P();
          	volumenDisponible.P(); volumenDisponible.P();
           	volumenDisponible.P(); volumenDisponible.P();
            	volumenDisponible.P(); volumenDisponible.P();
		volumenDisponible.P();
           	volumenDisponible.P(); volumenDisponible.P();
            	volumenDisponible.P(); volumenDisponible.P();
            
        	mutex.P();
        	cantidadArticuloTipo2 = cantidadArticuloTipo2 + 1;
        	mutex.V();

		tipo2Disponible .V();

      		}

    
   	 }


	public void crearPaquete(){

		tipo1Disponible.P(); tipo1Disponible.P(); tipo1Disponible.P();
		tipo2Disponible.P(); tipo2Disponible.P(); tipo2Disponible.P(); tipo2Disponible.P();

		mutex.P();
		
        	cantidadArticuloTipo1 = cantidadArticuloTipo1 - 3;
        	cantidadArticuloTipo2 = cantidadArticuloTipo2 - 4;

		mutex.V();
		
		for (int i=0; i<(3*10);i++){
			volumenDisponible.V();	//Se liberan 30 de volumen. 10 Por cada Articulo Tipo1 sacado.
		}

		for (int j=0; j<(4*15);j++){
			volumenDisponible.V();	//Se liberan 60 de volumen. 15 Por cada Articulo Tipo2 sacado.
		}


	}
  
  
}