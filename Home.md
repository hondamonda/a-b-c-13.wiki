Welcome to the a-b-c-13 wiki!

Задача 1 — Сумирай до 13
Дават ни се три числа a, b и c. Отпечатайте дали трите числа могат да се сумират до 13, като единственото нещо което можем да правим е да сменяме знака пред тях.

//Задача 1 — Сумирай до 13
//Дават ни се три числа a, b и c. Отпечатайте дали трите
//числа могат да се сумират до 13, като единственото 
//нещо което можем да правим е да сменяме знака пред тях.


import java.util.Scanner;

public class exam {

	public static void main(String[] args){

		Scanner scan = new Scanner(System.in);
		String[] array = scan.nextLine().split(" ");
		int a = Math.abs(Integer.parseInt(array[0]));
		int b = Math.abs(Integer.parseInt(array[1]));
		int c = Math.abs(Integer.parseInt(array[2]));
		scan.close();
		
		if (a + b + c < 13) {
			System.out.println("No");	
		}
		else if (a + b + c == 13) {
			System.out.println("Yes");
		}
		else {
			if(sum(sum(a, b), c) == 13) {
				System.out.println("Yes");
			}
			
			else if((sum(a, b) + c) == 13) {
				     System.out.println("Yes");
			}
			else if((sum(a, c) + b) == 13) {
				     System.out.println("Yes");
			}
			else if((sum(b, c) + a) == 13) {
				     System.out.println("Yes");
			}
			else {
				     System.out.println("No");
			}
		}
	}

	private static int sum(int a, int b) {
		if (a > b) {
		 return a - b;
		} else {
			return b-a;	
	 }
	
   }

}