import java.util.Scanner;
import java.time.Year;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int anoAtual = Year.now().getValue();
        System.out.print("Digite seu nome: ");
        String nome = scanner.nextLine();
System.out.print("Digite seu ano de nascimento: ");
        int anoNascimento = scanner.nextInt();
        int idade = anoAtual - anoNascimento;
        System.out.println("Olá " + nome + ", você tem " + idade + " anos.");

        scanner.close();
    }
}
-------------------------------------------------------------------------------------------
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        System.out.print("Digite o nome da primeira pessoa: ");
        String nome1 = scanner.nextLine();

        System.out.print("Digite a idade da primeira pessoa: ");
        int idade1 = scanner.nextInt();
        scanner.nextLine(); // limpa o buffer

        System.out.print("Digite o nome da segunda pessoa: ");
        String nome2 = scanner.nextLine();

        System.out.print("Digite a idade da segunda pessoa: ");
        int idade2 = scanner.nextInt();

        int diferenca = Math.abs(idade1 - idade2);

        System.out.println("\n--- RESULTADO ---");
        System.out.println("Pessoa 1: " + nome1 + " - Idade: " + idade1);
        System.out.println("Pessoa 2: " + nome2 + " - Idade: " + idade2);
        System.out.println("Diferença de idade de " + nome1 + " e " + nome2 + " são de " + diferenca + " anos");

        scanner.close();
    }
}
