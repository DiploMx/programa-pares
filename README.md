public class ParSumaK_DosArreglos {
    public static boolean existeParSuma(int[] A, int K) {
        int n = A.length;
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) { // evitar comparar consigo mismo
                if (A[i] + A[j] == K) {
                    System.out.println("Par encontrado: " + A[i] + " + " + A[j] + " = " + K);
                    return true;
                }
            }
        }
        return false;
    }

    public static void main(String[] args) {
        int[] arreglo = {1, 4, 7, 12, 5, 9};
        int K = 13;

        if (!existeParSuma(arreglo, K)) {
            System.out.println("No existe un par que sume " + K);
        }
    }
}
