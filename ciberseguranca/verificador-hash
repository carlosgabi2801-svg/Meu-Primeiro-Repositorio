"""
Verificador de Integridade de Arquivos (SHA-256)
Objetivo: Gerar o hash SHA-256 de um arquivo ou comparar com um hash original
para detectar alterações não autorizadas (conceito de Blue Team / Resposta a Incidentes).
"""

import hashlib
import os


def calcular_sha256(caminho_arquivo: str) -> str | None:
    """Lê um arquivo em blocos e retorna sua assinatura SHA-256 em hexadecimal."""
    sha256 = hashlib.sha256()

    try:
        # Abre o arquivo em modo leitura binária ('rb')
        with open(caminho_arquivo, "rb") as arquivo:
            # Lê o arquivo em pedaços de 4 KB (4096 bytes) para economizar memória RAM
            while bloco := arquivo.read(4096):
                sha256.update(bloco)

        return sha256.hexdigest()

    except FileNotFoundError:
        print("\n[Erro] Arquivo não encontrado. Verifique o caminho digitado.")
    except PermissionError:
        print("\n[Erro] Sem permissão para ler este arquivo.")
    except OSError as erro:
        print(f"\n[Erro] Falha ao acessar o arquivo: {erro}")

    return None


def limpar_caminho(entrada: str) -> str:
    """Remove aspas extras caso o usuário arraste o arquivo direto para o terminal."""
    return entrada.strip().strip('"').strip("'")


def main() -> None:
    while True:
        print("\n=== Verificador de Integridade SHA-256 ===")
        print("1 - Gerar hash SHA-256 de um arquivo")
        print("2 - Verificar integridade (comparar com hash esperado)")
        print("0 - Sair")

        opcao = input("\nEscolha uma opção: ").strip()

        if opcao == "0":
            print("Encerrando...")
            break

        if opcao not in {"1", "2"}:
            print("Opção inválida. Digite 1, 2 ou 0.")
            continue

        caminho = limpar_caminho(input("Digite ou arraste o caminho do arquivo: "))

        if not os.path.isfile(caminho):
            print("\n[Aviso] O caminho informado não corresponde a um arquivo válido.")
            continue

        hash_atual = calcular_sha256(caminho)
        if not hash_atual:
            continue

        print(f"\nArquivo: {os.path.basename(caminho)}")
        print(f"SHA-256: {hash_atual}")

        if opcao == "2":
            # Converte para minúsculas para evitar erro caso o hash colado esteja em MAIÚSCULAS
            hash_esperado = input("Cole o hash SHA-256 original esperado: ").strip().lower()

            if hash_atual == hash_esperado:
                print("\n[OK] INTEGRIDADE CONFIRMADA: O arquivo é autêntico e não foi alterado.")
            else:
                print("\n[ALERTA] HASH DIVERGENTE: O arquivo foi modificado ou está corrompido!")


if __name__ == "__main__":
    main()