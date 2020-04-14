Capybara é um framework de automação que usa como base o selenium webdriver. Foi construída e é mantida pela comunidade Ruby, desenvolvida inicialmente voltada a implementações de testes para aplicações Rails e pode-se testar aplicações web desenvolvidas em qualquer linguagem de programação. É uma ferramenta que possui sua DSL e por isso torna o trabalho muito mais simplificado do que no selenium.
Veja exemplo de automação de um acesso à uma página web:

describe 'Primeiro Scprit' do

     it 'visitar uma página' do
    
      visit 'https://www.youtube.com/'
      puts page.title
      expect(page.title).to eql 'YouTube'

     end

end

Bem simples e direto. Vale a pena conhecer.