# Labn2

```java
import java.io.PrintStream;
import java.util.Scanner;
import java.io.IOException;
public class Main {
    //Считает количество гласных в конкретном столбце
    static int countgl(char[][] mat, int col, int n) {
        int count = 0;
        for (int i = 0; i < n; i++) {
            if (mat[i][col] == 'a' || mat[i][col] == 'e' || mat[i][col] == 'i' || mat[i][col] == 'o' || mat[i][col] == 'u' || mat[i][col] == 'y'||
                    mat[i][col] == 'A' || mat[i][col] == 'E' || mat[i][col] == 'I' || mat[i][col] == 'O' || mat[i][col] == 'U' || mat[i][col] == 'Y') {
                count++;
            }
        }
        return count;
    }
    // Считает сумму ASCII-кодов в конкретном столбце
    static int countAs(char[][] mat, int col, int n) {
        int sum = 0;
        for (int i = 0; i < n; i++) {
            sum += (int) mat[i][col];
        }
        return sum;
    }
    public static Scanner in = new Scanner(System.in);
    public static PrintStream out = System.out;
    public static void main(String[] args)throws IOException {
        // 1. Считываем размер массива N
        out.print("Введите размер массива N: ");
        int n = in.nextInt();

        // Создаем двумерный массив символов размером N x N
        char[][] matrix = new char[n][n];

        // Считываем элементы массива
        out.println("Введите элементы массива (символы):");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                matrix[i][j] = 	(char)System.in.read();
            }
        }

        //Вывод массива
        out.println("Введенный массив:");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                out.print(matrix[i][j] + " ");
            }
            out.println();
        }


        // ПУНКТ 2: Сортировка столбцов

        for (int i = 0; i < n - 1; i++) {
            for (int j = 0; j < n - i - 1; j++) {
                // Считаем гласные в текущем столбце (j) и следующем (j+1)
                int gl1 = countgl(matrix, j, n);
                int gl2 = countgl(matrix, j + 1, n);

                boolean swap = false;

                // Если гласных меньше в следующем столбце — меняем swap
                if (gl1> gl2) {
                    swap = true;
                }
                // Если гласных поровну, сравниваем сумму ASCII-кодов
                else if (gl1 == gl2) {
                    int sum1 = countAs(matrix, j, n);
                    int sum2 = countAs(matrix, j + 1, n);
                    if (sum1 > sum2) {
                        swap = true;
                    }
                }

                // Если нужно, то меняем столбцы местами
                if (swap) {
                    for (int r = 0; r < n; r++) {
                        char z = matrix[r][j];
                        matrix[r][j] = matrix[r][j + 1];
                        matrix[r][j + 1] = z;
                    }
                }
            }
        }

        // Вывод результата, чтобы проверить
        out.println("Матрица после сортировки столбцов:");
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                out.print(matrix[i][j] + " ");
            }
            out.println();
        }




        // ПУНКТ 3: Найти самый частый символ (без учёта регистра)

        int[] charCount = new int[26]; // Счетчик для 26 букв латинского алфавита

        // 1. Считаем частоту (приводим заглавные к строчным через)
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                char c = matrix[i][j];
                if (c >= 'A' && c <= 'Z') {
                    c = (char) (c + ('a'-'A'));
                }
                charCount[c - 'a']++;
            }
        }

        // 2. Находим максимальную частоту
        int maxCount = 0;
        for (int i = 0; i < 26; i++) {
            if (charCount[i] > maxCount) {
                maxCount = charCount[i];
            }
        }

        // 3. Выводим все буквы с максимальной частотой
        out.print("Самый частый символ(ы): ");
        for (int i = 0; i < 26; i++) {
            if (charCount[i] == maxCount) {
                out.print((char) (i + 'a') + " ");
            }
        }
        out.println();




        //ПУНКТ 4: Спираль против часовой стрелки с центра

        out.print("Спираль: ");

        int row = n / 2;
        int col = n / 2;
        int dRow = 0;   // влево
        int dCol = -1;

        int stepLength = 1; // Длина текущего отрезка
        int stepsMade = 0;  // Сколько шагов сделано в текущем отрезке
        int turns = 0;      // Сколько раз повернули

        for (int i = 0; i < n * n; i++) {
            // 1. Выводим текущий элемент
            out.print(matrix[row][col] + " ");

            // 2. Если это последний элемент, дальше шагать не нужно
            if (i == n * n - 1)
                break;

            // 3. Делаем шаг
            row += dRow;
            col += dCol;
            stepsMade++;

            // 4. Если прошли нужное количество шагов для текущего отрезка
            if (stepsMade == stepLength) {
                stepsMade = 0; // Сбрасываем счетчик шагов
                turns++;       // Считаем поворот

                // Поворот против часовой стрелки(((0,-1)-влево, (1,0)-вниз, (0,1)-вправо, (-1,0)-вверх)
                int t = dRow;
                dRow = -dCol;
                dCol = t;

                // Каждые два поворота длина отрезка увеличивается на 1
                if (turns % 2 == 0) {
                    stepLength++;
                }
            }
        }
        out.println();




        // ПУНКТ 5: Шифрование (смена регистра на противоположный)

        out.println("Зашифрованный массив (смена регистра):");

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                char c = matrix[i][j];

                // Если буква заглавная — делаем строчной
                if (c >= 'A' && c <= 'Z') {
                    matrix[i][j] = (char) (c + ('a'-'A'));
                }
                // Если буква строчная — делаем заглавной
                else if (c >= 'a' && c <= 'z') {
                    matrix[i][j] = (char) (c - ('a'-'A'));
                }

                // Выводим измененный символ
                out.print(matrix[i][j] + " ");
            }
            out.println();
        }
    }
}
```
