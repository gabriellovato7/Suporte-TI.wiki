# Modelo Conceitual e Classes de Domínio

```mermaid
classDiagram
    class Cliente {
        +nome: string
        +cpfCnpj: string
        +contato: string
        +solicitarAtendimento()
    }

    class Solicitacao {
        +descricao: string
        +dataAbertura: datetime
        +prioridade: string
        +status: string
    }

    class Atendente {
        +nome: string
        +realizarTriagem()
        +classificarProblema()
    }

    class TecnicoSuporte {
        +nome: string
        +diagnosticarRemoto()
        +escalarParaEspecialista()
    }

    class TecnicoCampo {
        +nome: string
        +agendarVisita()
        +realizarDiagnosticoPresencial()
    }

    class Administrador {
        +nome: string
        +aprovarProposta()
        +gerenciarPlanos()
    }

    class Lideranca {
        +nome: string
        +analisarRelatorios()
        +proporMelhorias()
    }

    class Plano {
        +tipo: string
        +descricao: string
        +valor: float
    }

    class Atendimento {
        +tipo: string
        +status: string
        +dataHora: datetime
    }

    class Fatura {
        +valor: float
        +metodoPagamento: string
        +status: string
    }

    class Cancelamento {
        +motivo: string
        +multaAplicada: boolean
    }

    class Avaliacao {
        +nota: int
        +comentario: string
    }

    class RelatorioNPS {
        +dataGeracao: date
        +detratores: int
        +promotores: int
    }

    class Sistema {
        +validarDocumento()
        +gerarRelatorioNPS()
        +notificarCliente()
    }

    Cliente "1" --> "0..*" Solicitacao : Realiza
    Solicitacao "1" --> "0..1" Atendimento : Gera
    Atendente "1" --> "0..*" Solicitacao : Gerencia

    Atendimento "1" --> "0..1" TecnicoSuporte : Envolve (Remoto)
    Atendimento "1" --> "0..1" TecnicoCampo : Envolve (Presencial)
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
