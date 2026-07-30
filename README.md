#include <stdio.h>

#ifdef _WIN32
#include <windows.h>
#define DELAY(ms) Sleep(ms)
#else
#include <unistd.h>
#define DELAY(ms) usleep((ms) * 1000)
#endif

int main() {
    char *frames[] = {
        "[          ]",
        "[==        ]",
        "[====      ]",
        "[======    ]",
        "[========  ]",
        "[==========]",
        "[**********]"
    };

    int i, j;

    printf("=== Tube Light Glowing Simulation ===\n\n");

    for (i = 0; i < 5; i++) {   // Repeat animation 5 times
        for (j = 0; j < 7; j++) {
            printf("\rTube Light %s", frames[j]);
            fflush(stdout);
            DELAY(300);
        }
    }

    printf("\n\nTube Light is Fully Glowing!\n");

    return 0;
}
