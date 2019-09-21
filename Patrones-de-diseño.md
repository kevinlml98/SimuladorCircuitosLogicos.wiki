# Builder

Se encarga de la fabricación e inclusión de las compuertas en la lista.

   public void addfirst (String gateName, int number){

        if (this.nodeFirst == null){
            this.nodeFirst = new node(gateName, checkNumberGate(number));
         

        }else{

            node n = new node(gateName, checkNumberGate(number));

            n.nextNode =  this.nodeFirst;
            this.nodeFirst = n;
          

        }
    }