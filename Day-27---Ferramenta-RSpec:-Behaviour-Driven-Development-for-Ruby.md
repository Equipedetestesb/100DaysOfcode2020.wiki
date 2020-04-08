Aprendendo utilização da ferramenta RSpec. O RSpec é uma ferramenta de teste de 'Linguagem Específica de Domínio' do computador, escrita na linguagem de programação Ruby para testar o código Ruby. É uma estrutura de desenvolvimento orientada a comportamento que é amplamente usada em aplicativos de produção. Para pegar todas as extensões do RSpec é criado um arquivo Gemfile é onde é gravada todas as dependências do RSpec. Importadas as dependências, foi criado um código básico para testar a ferramenta.

describe 'suite rspec' do

    it 'soma de valores' do
        soma = 10 + 5
        expect(soma).to eql 15
    end
 end