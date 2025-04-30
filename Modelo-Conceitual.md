# Modelo Conceitual e Classes de Domínio

```mermaid
classDiagram
    class Cliente {
	    -nome: string
	    -cpfCnpj: string
        -dataNascimento: date
	    -email: string
	    +solicitarAtendimento()
    }

    class Solicitacao {
	    -descricao: string
        -isPresencial: boolean
        -endereco: string
	    -dataAbertura: date
	    -prioridade: string
	    -status: string
    }

    class Atendente {
	    -nome: string
        -codigoAtendente: int
	    +realizarTriagem()
	    +classificarProblema()
    }

    class TecnicoSuporte {
	    -nome: string
	    -isCampo: boolean
        -codigoTecnico: int
	    +diagnosticarRemoto()
	    +escalarParaEspecialista()
    }

    class Administrador {
	    -nome: string
        -codigoAdm: int
	    +aprovarProposta()
	    +gerenciarPlanos()
    }

    class Lideranca {
	    -nome: string
        -codigoLideranca: int
	    +analisarRelatorios()
	    +proporMelhorias()
    }

    class Plano {
	    -tipo: string
	    -descricao: string
	    -valor: float
        -isPersonalizado: boolean
    }

    class Atendimento {
	    -tipo: string
	    -status: string
	    -dataHora: date
    }

    class Cancelamento {
	    -motivo: string
	    -multaAplicada: boolean
        -isReembolso: boolean
    }

    class Avaliacao {
	    -nota: int
	    -comentario: string
    }

    class RelatorioNPS {
	    -dataGeracao: date
	    -detratores: int
	    -promotores: int
        -neutros: int
    }

    class Sistema {
	    +validarDocumento()
	    +gerarRelatorioNPS()
	    +notificarCliente()
    }

    class Fatura {
	    -valor: float
	    -metodoPagamento: string
	    -status: string
    }

    Cliente "1" --> "0..*" Solicitacao : Realiza
    Solicitacao "1" --> "0..1" Atendimento : Gera
    Atendente "1" --> "0..*" Atendimento : Verifica
    Atendimento "1" --> "0..1" TecnicoSuporte : Envolve (Remoto, Presencial)
    Atendimento "1" --> "0..1" Avaliacao : Gera
    Cliente "1" --> "1" Plano : Contrata
    Cliente "1" --> "0..1" Cancelamento : Solicita
    Administrador "1" --> "0..*" Plano : Aprova
    Plano "1" --> "0..*" Fatura : Gera
    Lideranca "1" --> "1..*" RelatorioNPS : Analisa
    Avaliacao "0..*" --> "1" RelatorioNPS : Compõe
    Sistema --> Atendimento : Gerencia fluxo
    Sistema --> Fatura : Processa pagamentos
    Sistema --> RelatorioNPS : Consolida dados
