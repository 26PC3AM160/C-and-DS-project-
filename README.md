# C-and-DS-project-
#include <stdbool.h>
#include <string.h>

bool matchReplacement(char* s, char* sub, char** mappings, int mappingsSize, int* mappingsColSize) {
    bool allowed[256][256] = {false};

    for (int i = 0; i < 256; i++)
        allowed[i][i] = true;

    for (int i = 0; i < mappingsSize; i++) {
        unsigned char a = mappings[i][0];
        unsigned char b = mappings[i][1];
        allowed[a][b] = true;
    }

    int n = strlen(s);
    int m = strlen(sub);

    for (int i = 0; i <= n - m; i++) {
        int j;

        for (j = 0; j < m; j++) {
            unsigned char a = sub[j];
            unsigned char b = s[i + j];

            if (!allowed[a][b])
                break;
        }

        if (j == m)
            return true;
    }

    return false;
}