//Método picklist  
    public List<SelectOption> getMinhaOpcoes(){
        
        //Mapear o campo de lista de seleção/picklist que desejo listar  
        Schema.DescribeFieldResult describeResult = Imoveis__c.TipoImovel__c.getDescribe();
        
        //Listar as opções válidas dentro do campo
        List<Schema.PicklistEntry> entries = describeResult.getPickListValues();
        
        //Criar variável de retorno do tipo de lista para o objeto SelectOption
        List<SelectOption> optionsToReturn = new List<SelectOption>();
        
        //Adicionar as opções do campo listado
        for(Schema.PicklistEntry pEntry : entries){
            
            //se a opção esta ativa
            ///Ou pode aplicar o filtro que quiser, caso não queria mostar todas as opções
            if(pEntry.isActive()){
                
                //Adiciona o nome e o valor na variável retorno
                optionsToReturn.add(new SelectOption(pEntry.getValue(), pEntry.getLabel()));
            }                       
        }
        //Retorna a lista de select options
        return optionsToReturn;	          
    }