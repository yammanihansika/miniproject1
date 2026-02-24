# miniproject1
import java.util.Scanner;
import java.util.Random;

public class QuizGame {

    static final String GREEN = "\u001B[32m";
    static final String RED = "\u001B[31m";
    static final String BLUE = "\u001B[34m";
    static final String RESET = "\u001B[0m";

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        Random random = new Random();

        boolean fiftyUsed = false;
        boolean audienceUsed = false;

        String[] questions = {
                "1. Which language is platform independent?",
                "2. Which keyword is used for inheritance?",
                "3. Which method is entry point of Java?",
                "4. Which company developed Java?",
                "5. Which keyword is used to create object?",
                "6. Which collection allows duplicates?",
                "7. Which operator is used for comparison?",
                "8. Which keyword is used to stop inheritance?",
                "9. Which package contains Scanner class?",
                "10. Which JVM component loads classes?"
        };

        String[][] options = {
                {"A. C", "B. C++", "C. Java", "D. Python"},
                {"A. this", "B. extends", "C. super", "D. import"},
                {"A. start()", "B. run()", "C. main()", "D. init()"},
                {"A. Google", "B. Microsoft", "C. Sun Microsystems", "D. Apple"},
                {"A. new", "B. class", "C. object", "D. create"},
                {"A. Set", "B. Map", "C. List", "D. Tree"},
                {"A. =", "B. !=", "C. ==", "D. <="},
                {"A. final", "B. static", "C. private", "D. protected"},
                {"A. java.util", "B. java.io", "C. java.lang", "D. java.sql"},
                {"A. Class Loader", "B. JIT", "C. Heap", "D. Stack"}
        };

        char[] answers = {'C','B','C','C','A','C','C','A','A','A'};
        int[] rewards = {1000,2000,5000,10000,20000,40000,80000,160000,320000,1000000};

        System.out.println(GREEN + "🎮 WELCOME TO JAVA QUIZ GAME 🎮" + RESET);

        for (int i = 0; i < questions.length; i++) {

            System.out.println("\n" + questions[i]);
            for (String opt : options[i]) {
                System.out.println(opt);
            }

            if (i < 9) {
                System.out.println("E. Use Lifeline");
            }

            System.out.print("Choose option: ");
            char choice = sc.next().toUpperCase().charAt(0);

            // LIFELINE OPTION
            if (choice == 'E' && i < 9) {

                if (!fiftyUsed || !audienceUsed) {
                    System.out.println(BLUE + "Available Lifelines:" + RESET);
                    if (!fiftyUsed) System.out.println("1. 50/50");
                    if (!audienceUsed) System.out.println("2. Audience Poll");

                    System.out.print("Select lifeline: ");
                    int life = sc.nextInt();

                    if (life == 1 && !fiftyUsed) {
                        fiftyUsed = true;
                        System.out.println(BLUE + "50/50 Lifeline Used" + RESET);
                        System.out.println("Correct Answer: " + answers[i]);
                        continue;
                    } 
                    else if (life == 2 && !audienceUsed) {
                        audienceUsed = true;
                        int percent = random.nextInt(30) + 50;
                        System.out.println(BLUE + "Audience Poll: " + answers[i] + 
                                           " got " + percent + "% votes" + RESET);
                        continue;
                    } 
                    else {
                        System.out.println(RED + "Lifeline already used!" + RESET);
                        continue;
                    }
                } 
                else {
                    System.out.println(RED + "No lifelines left!" + RESET);
                    continue;
                }
            }

            // ANSWER CHECK
            if (choice == answers[i]) {
                System.out.println(GREEN + "✅ Correct Answer!" + RESET);
                System.out.println(GREEN + "🎉 You won ₹" + rewards[i] + RESET);
            } else {
                System.out.println(RED + "❌ Wrong Answer!" + RESET);
                System.out.println(RED + "Game Over! You won ₹" + 
                                   (i == 0 ? 0 : rewards[i - 1]) + RESET);
                sc.close();
                return;
            }
        }

        System.out.println(GREEN + 
            "🏆 CONGRATULATIONS! YOU WON ₹10,00,000 🏆" + RESET);
        sc.close();
    }
}
