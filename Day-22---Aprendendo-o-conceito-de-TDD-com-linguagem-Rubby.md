Hoje foi o dia de entender o significado de TDD na prática. Test Driven Development (TDD) ou em português Desenvolvimento guiado por testes é uma técnica de desenvolvimento de software que se relaciona com o conceito de verificação e validação e se baseia em um ciclo curto de repetições. A partir deste conceito que foi construído a classe Sports, ver abaixo o código construído em linguagem Rubby:

class Sports
   attr_accessor :lista

    def initialize
        self.lista = []
    end

    def put(esporte)
        self.lista.push(esporte)  
    end

end


describe Sports do

    it 'deve adicionar um esporte' do
        sp = Sports.new

        sp.put('Corrida')
        expect(sp.lista).to eql ['Corrida']
    end

    it 'deve adicionar uma lista de esportes' do
        sp = Sports.new
        sp.put('Vôlei')
        sp.put('Skim')
        sp.put('Natação')
        expect(sp.lista).to include 'Skim'

        res = sp.lista.size > 0

        expect(res).to be true

    end

    it 'o primeiro da lista' do
        sp = Sports.new
        sp.put('Vôlei')
        sp.put('Skim')
        sp.put('Natação')

        expect(sp.lista).to start_with ('Vôlei')

    end

    it 'o ultimo da lista' do
        sp = Sports.new
        sp.put('Vôlei')
        sp.put('Skim')
        sp.put('Natação')

        expect(sp.lista).to end_with ('Natação')

    end

    it 'conter parte do nome' do
        esporte = 'skim board'
        expect(esporte).to match(/board/)
        expect(esporte).not_to match(/Vôlei/)
    end


end