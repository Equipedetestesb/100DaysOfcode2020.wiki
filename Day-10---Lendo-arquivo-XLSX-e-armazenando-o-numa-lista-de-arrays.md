Este desenvolvimento foi realizado na IDE Intellij IDEA.
Passo 1: Colocar o arquivo XLSX na raiz do projeto.
Passo 2: Instalar o plugin do Lombok
Passo 3: Instalar a ultima dependência do Lombok:
<!-- https://mvnrepository.com/artifact/org.projectlombok/lombok -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.18.12</version>
    <scope>provided</scope>
</dependency>

Passo 4: Criar 03 classes:  a classe principal, a classe que irá gerenciar a planilha e a classe que irá configurar os gets e sets das informações das células da planilha.

A primeira classe a ser criada foi a classe "Cheque", de gets e sets, onde o lombok possui o recurso de builder para fazer este processo de criação:

package tests;


import lombok.Builder;
import lombok.Data;

import java.math.BigDecimal;
import java.util.Date;

@Data
@Builder
public class Cheque {
    private Date data;
    private Integer numeroCheque;
    private String nome;
    private BigDecimal valor;
    private String status;
    private Integer qtdeParcelas;
    private String formulaTotal;
}   

A segunda classe criada foi a "GerenciadorCheques" onde a lista de arrays é criada e preenchida com o conteúdo da planilha. Nesta classe encontra-se o método iterator para percorrer a lista e o método de imprimir o que está na lista de arrays.

package tests;

import lombok.Cleanup;
import org.apache.commons.collections4.IteratorUtils;
import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.Row;
import org.apache.poi.ss.usermodel.Sheet;
import org.apache.poi.ss.usermodel.Workbook;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;

import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

import static com.sun.org.apache.xml.internal.security.keys.keyresolver.KeyResolver.iterator;

public class GerenciadorCheques {

    public List<Cheque> criar() throws IOException {

        List<Cheque> cheques = new ArrayList<>(); //Lista que armazenará as infomeações do XLSX

        //Recuperando o Arquivo XLSX
        @Cleanup FileInputStream file = new FileInputStream( "src/test/resources/Planilinha.xlsx");

        //Abrindo o arquivo XLSX
        Workbook workbook = new XSSFWorkbook(file);

        //Setando a primeira aba da planilha
        Sheet sheet = workbook.getSheetAt( 0);

        //Setando as linhas
        List<Row> rows = (List<Row>) toList(sheet.iterator());

        //remove a primeira linha, o cabecalho
        rows.remove(0);

        //Percorrendo cada linha, para isso será utilizado o Lambda
        rows.forEach(row ->{

            //Setando as células
            List<Cell> cells = (List<Cell>) toList(row.cellIterator());

            //Criando o objeto
            Cheque cheque = Cheque.builder()
                    .data(cells.get(0).getDateCellValue())
                    .numeroCheque((int)cells.get(1).getNumericCellValue())
                    .nome(cells.get(2).getStringCellValue())
                    .valor(new BigDecimal(cells.get(3).getNumericCellValue()))
                    .status(cells.get(4).getStringCellValue())
                    .qtdeParcelas((int)cells.get(5).getNumericCellValue())
                    .formulaTotal(cells.get(6).getCellFormula())
                    .build();

            cheques.add(cheque);


        });

        return cheques; //a lista de arrays declarada lá no início
    }

    public List<?> toList(Iterator<?> iterator){
        return IteratorUtils.toList(iterator);
    }

    public void imprimir(List<Cheque> cheques){
        cheques.forEach(System.out::println);
    }
}

Finalmente foi criada a classe que executa e chama o método de imprimir a lista, mostrando os dados coletados da planilha:

package tests;


import net.bytebuddy.agent.builder.AgentBuilder;
import org.junit.jupiter.api.Test;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

import java.io.IOException;
import java.util.List;
import java.util.concurrent.TimeUnit;

import static org.junit.jupiter.api.Assertions.assertEquals;

public class SignTest {
    @Test
    public void manipulandoExcel() throws IOException {
        
        //Instancia do gerenciador
        GerenciadorCheques gerenciadorCheques = new GerenciadorCheques();

        List<Cheque> chequesNovos  = gerenciadorCheques.criar();

        gerenciadorCheques.imprimir(chequesNovos);

    }
}