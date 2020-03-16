package tests;


import org.junit.jupiter.api.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

import java.util.concurrent.TimeUnit;

public class PesquisaTest {
    @Test // sinalização de que a classe receberá métodos de teste
    public void testFazerPesquisa(){
        System.setProperty("webdriver.chrome.driver", "C:\\100DaysOfCode2Java\Drivers\\chromedriver.exe");//o caminho onde está o driver
        WebDriver navegador = new ChromeDriver();//instância que abre o browser
        navegador.manage().timeouts().implicitlyWait(5, TimeUnit.SECONDS);//aguarda 5 segundos para garantir que todas as informações sejam carregadas na página

        navegador.get("http://www.google.com.br");//abre a página
        navegador.findElement(By.name("q")).sendKeys("Testes");//insere no "Testes" no campo de pesquisa
        navegador.findElement(By.name("btnK")).click();//clica no botão de pesquisar
        navegador.quit();//fecha a página
    }
}