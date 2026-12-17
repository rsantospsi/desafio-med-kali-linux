Projeto: Simulação de Ataques de Senhas com Medusa e Kali Linux

#!/bin/bash

# =====================================================
# PROJETO DIO - MEDUSA COM KALI LINUX
# Linguagem: Bash
# Sistema: Kali Linux
# =====================================================

clear

# -----------------------------------------------------
# FUNCAO 1 - APRESENTACAO
# -----------------------------------------------------

apresentacao() {
    echo "================================================="
    echo "       PROJETO DIO - MEDUSA E KALI LINUX"
    echo "================================================="
    echo ""
    echo "Objetivo:"
    echo "Conhecer a ferramenta Medusa e compreender"
    echo "o conceito de ataques de forca bruta."
    echo ""
    echo "Este projeto possui finalidade educacional."
    echo "Nao executa tentativas reais de autenticacao."
    echo ""
}

# -----------------------------------------------------
# FUNCAO 2 - PREPARACAO DO AMBIENTE
# -----------------------------------------------------

preparar_ambiente() {

    echo ""
    echo "Preparando o ambiente..."

    sudo apt update

    sudo apt install medusa nmap -y

    echo ""
    echo "Verificando ferramentas..."

    if command -v medusa >/dev/null 2>&1; then
        echo "[OK] Medusa instalada."
    else
        echo "[ERRO] Medusa nao encontrada."
    fi

    if command -v nmap >/dev/null 2>&1; then
        echo "[OK] Nmap instalado."
    else
        echo "[ERRO] Nmap nao encontrado."
    fi

    echo ""
    read -p "Pressione ENTER para continuar..."
}

# -----------------------------------------------------
# FUNCAO 3 - RECONHECIMENTO DO LABORATORIO
# -----------------------------------------------------

reconhecimento() {

    echo ""
    echo "=========================================="
    echo "       RECONHECIMENTO DE REDE"
    echo "=========================================="

    if ! command -v nmap >/dev/null 2>&1; then
        echo "Nmap nao encontrado. Prepare o ambiente."
        return
    fi

    read -p "Digite o IP da maquina do laboratorio: " IP

    if [ -z "$IP" ]; then
        echo "Nenhum IP informado."
        return
    fi

    echo ""
    echo "Confirme que o equipamento pertence"
    echo "ao seu laboratorio e que voce tem autorizacao."

    read -p "Deseja continuar? (s/n): " CONFIRMACAO

    if [[ "$CONFIRMACAO" != "s" && "$CONFIRMACAO" != "S" ]]; then
        echo "Operacao cancelada."
        return
    fi

    echo ""
    echo "Iniciando reconhecimento..."

    nmap -sV "$IP"

    echo ""
    echo "Reconhecimento concluido."

    read -p "Pressione ENTER para continuar..."
}

# -----------------------------------------------------
# FUNCAO 4 - VERIFICACAO DA MEDUSA
# -----------------------------------------------------

verificar_medusa() {

    echo ""
    echo "=========================================="
    echo "       VERIFICACAO DA MEDUSA"
    echo "=========================================="

    if command -v medusa >/dev/null 2>&1; then

        echo "[OK] Medusa encontrada."
        echo ""
        echo "Informacoes de utilizacao:"
        medusa -h

    else

        echo "[ERRO] Medusa nao instalada."
        echo "Execute a opcao de preparacao do ambiente."

    fi

    read -p "Pressione ENTER para continuar..."
}

# -----------------------------------------------------
# FUNCAO 5 - SIMULACAO EDUCATIVA
# -----------------------------------------------------

simulacao() {

    echo ""
    echo "=========================================="
    echo "       SIMULACAO DE BRUTE FORCE"
    echo "=========================================="

    echo ""
    echo "Brute Force e uma tecnica que consiste"
    echo "em testar diversas combinacoes de senhas"
    echo "para tentar descobrir uma credencial."

    echo ""
    echo "Exemplo ficticio de tentativas:"

    echo "[1] usuario: aluno | senha: 123456"
    echo "[2] usuario: aluno | senha: senha123"
    echo "[3] usuario: aluno | senha: exemplo2026"

    echo ""
    echo "Esses registros sao apenas ilustrativos."
    echo "Nenhuma senha foi testada em um servico real."

    read -p "Pressione ENTER para continuar..."
}

# -----------------------------------------------------
# FUNCAO 6 - MEDIDAS DE PROTECAO
# -----------------------------------------------------

protecao() {

    echo ""
    echo "=========================================="
    echo "       MEDIDAS DE PROTECAO"
    echo "=========================================="

    echo ""
    echo "1 - Utilizar senhas fortes."
    echo "2 - Ativar autenticacao multifator."
    echo "3 - Limitar tentativas de login."
    echo "4 - Monitorar registros de acesso."
    echo "5 - Bloquear acessos suspeitos."
    echo "6 - Atualizar os sistemas."
    echo "7 - Desativar servicos desnecessarios."
    echo "8 - Restringir acessos por IP."

    echo ""
    read -p "Pressione ENTER para continuar..."
}

# -----------------------------------------------------
# FUNCAO 7 - MENU PRINCIPAL
# -----------------------------------------------------

menu() {

    while true; do

        clear

        apresentacao

        echo "=============== MENU PRINCIPAL ==============="
        echo ""
        echo "1 - Preparar ambiente Kali Linux"
        echo "2 - Reconhecimento do laboratorio"
        echo "3 - Verificar ferramenta Medusa"
        echo "4 - Simulacao educativa de Brute Force"
        echo "5 - Medidas de protecao"
        echo "0 - Encerrar projeto"
        echo ""
        echo "==============================================="

        read -p "Escolha uma opcao: " OPC

        case "$OPC" in

            1)
                preparar_ambiente
                ;;

            2)
                reconhecimento
                ;;

            3)
                verificar_medusa
                ;;

            4)
                simulacao
                ;;

            5)
                protecao
                ;;

            0)
                echo ""
                echo "Projeto encerrado."
                exit 0
                ;;

            *)
                echo ""
                echo "Opcao invalida."
                sleep 2
                ;;

        esac

    done
}

# -----------------------------------------------------
# INICIO DO PROGRAMA
# -----------------------------------------------------

menu

