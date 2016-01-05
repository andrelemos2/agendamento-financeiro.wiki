Sistema Simples para agendamento financeiro (Transferência Bancária).
====================================================================

[Agendamento Bancário](https://github.com/andrelemos2/agendamento-financeiro.git)

Foram utilizadas algumas tecnologias e frameworks do mundo java entre elas:

### Build e Dependêcias
* [Maven](https://pt.wikipedia.org/wiki/Apache_Maven)

```xml
<dependency>
  <groupId>com.sun.faces</groupId>
  <artifactId>jsf-api</artifactId>
  <version>${jsf.api.version}</version>
</dependency>
```

### Teste Unitário
* [JUnit](https://pt.wikipedia.org/wiki/JUnit)

  - Utilizado Design Pattern Builder para melhor leitura dos testes:

```java
      @Test
      public void calculaTaxaC() {
		Agendamento agendamento = new AgendamentoBuilder()
				.comContaDe("05050-1")
				.comContaPara("04949-0")
				.comDataAgendamento(LocalDate.now().plusDays(4))
				.comValor(BigDecimal.TEN)
				.comTipoOperacao(TipoOperacao.C)
				.comCalculoValor()
				.construir();
		
		BigDecimal valorTotal = agendamento.getValor();

		assertEquals(new BigDecimal("10.083").doubleValue(), valorTotal.doubleValue(), 0.0001);
	}
```

### Interface Usuário
* [JSF 2](https://pt.wikipedia.org/wiki/JavaServer_Faces)
