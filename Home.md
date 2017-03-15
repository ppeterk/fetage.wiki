import java.util.*;
public class fetage {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		

			Scanner leia = new Scanner(System.in);
			
			System.out.println("\n----------- FETAGE -------------\n");
			System.out.println("Código	Descrição	Carga Horária");
			System.out.println("   1	Introdução ao PHP	10");
			System.out.println("   2	Script SHELL  	    	 7");
			System.out.println("   3	Windows 10 e a segurança 3");
			System.out.println("   4	Firewall, os segredos!!! 4");
			System.out.println("   5	Desvendando o MySql      4");
			System.out.println("   6	Android VS IOS           2\n");

			int codCurso;
			int cargaHorariaTotal = 0;
			char flag;

			int codAluno[] = new int[60];
			int cursosMatriculados[][] = new int[60][6];

			for (int i = 0; i < 60; i++) {

				cargaHorariaTotal = 0;

				
				do {
					System.out.println("Digite o Código do ALUNO: ");
					codAluno[i] = leia.nextInt();

					if (codAluno[i] < 0) {
						System.err.println("O código do ALUNO deve ser maior que 0!");
					}
				} while (codAluno[i] < 0);

				
				do {
					
					
					codCurso = codCurso ();

					
					


					//[codCurso - 1] porque o vetor inicializa com ZERO
					if (cursosMatriculados[i][codCurso - 1] == 0) {
						switch (codCurso) {
						case 1:
							cargaHorariaTotal += 10;
							cursosMatriculados[i][codCurso - 1] += 10;
							break;
						case 2:
							cargaHorariaTotal += 7;
							cursosMatriculados[i][codCurso - 1] += 7;
							break;
						case 3:
							cargaHorariaTotal += 3;
							cursosMatriculados[i][codCurso - 1] += 3;
							break;
						case 4:
							cargaHorariaTotal += 4;
							cursosMatriculados[i][codCurso - 1] += 4;
							break;
						case 5:
							cargaHorariaTotal += 4;
							cursosMatriculados[i][codCurso - 1] += 4;
							break;
						case 6:
							cargaHorariaTotal += 2;
							cursosMatriculados[i][codCurso - 1] += 2;
							break;

						}
					}else{
						System.err.println("Curso já cadastrado para esse aluno!");
					}

					if (cargaHorariaTotal < 12) {
						System.out.println("Cadastre um novo curso (total C/H: " + cargaHorariaTotal + ")!");
					} else {
						do {
							System.out.println(
									"Deseja cadastrar mais um CURSO (total C/H: " + cargaHorariaTotal + ") (s/n)?");
							flag = leia.next().charAt(0);
							if (flag != 'n' && flag != 's') {
								System.err.println("Digite apenas (s/n)!");
							}
						} while (flag != 'n' && flag != 's');

						if (flag == 'n') {
							break;
						}

					}
				} while (true);
				System.out.println("======== Relatório Intermediário =======");
				System.out.println("Código ALUNO: " + codAluno[i]);
				System.out.println("Total de Carga Horária: " + cargaHorariaTotal);
				System.out.println("========================================");

				do {
					System.out.println("Deseja cadastrar OUTRO aluno (s/n)?");
					flag = leia.next().charAt(0);
					if (flag != 'n' && flag != 's') {
						System.err.println("Digite apenas (s/n)!");
					}
				} while (flag != 'n' && flag != 's');

				if (flag == 'n') {
					break;
				}
		

			System.out.println("======== Relatório FINAL =======");
			/*System.out.println("1	Introdução ao PHP       : " + curso1 + " alunos");
			System.out.println("2	Script SHELL            : " + curso2 + " alunos");
			System.out.println("3	Windows 10 e a segurança: " + curso3 + " alunos");
			System.out.println("4	Firewall, os segredos!!!: " + curso4 + " alunos");
			System.out.println("5	Desvendando o MySql     : " + curso5 + " alunos");
			System.out.println("6	Android VS IOS          : " + curso6 + " alunos");
	*/
		}
			
	
	}
	
	public static int codCurso () {
		
		Scanner leia = new Scanner (System.in);
		
		int codCurso;
		
		do {
			System.out.println("Digite o Código do CURSO: ");
			codCurso = leia.nextInt();

			if (codCurso < 1 || codCurso > 6) {
				System.err.println("O código do CURSO deve ser entre 1 e 6!");
			}
		} while (codCurso < 1 || codCurso > 6);
		
		return codCurso;
		
		
	}

}
