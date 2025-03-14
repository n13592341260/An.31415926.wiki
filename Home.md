#include <stdio.h>
#include <windows.h>
#include <conio.h>

void draw_kunkun(const char* action) {
    system("cls");
    printf("\n  --------蔡徐坤篮球模拟器--------\n\n");
    
    // 绘制坤坤的ASCII艺术
    printf("     %s\n", action);
    printf("      O\n");
    printf("     /|\\\n");
    printf("     / \\\n");
    
    // 篮球相关绘制
    if(strstr(action, "运球")) {
        printf("    ⚽\n");
    } else if(strstr(action, "投篮")) {
        printf("       ╲⚽\n");
        printf("        ██\n");
        printf("       █篮筐██\n");
    } else if(strstr(action, "庆祝")) {
        printf("    \\O/\n");
        printf("     | \n");
        printf("    / \\\n");
    }
}

int main() {
    int frame = 0;
    while(!_kbhit()) {  // 按任意键退出
        frame = (frame + 1) % 3;
        
        switch(frame) {
            case 0:
                draw_kunkun("运球中 >>");
                printf("\nBGM：鸡你太美～\n");
                break;
            case 1:
                draw_kunkun("转身投篮！");
                printf("\n 篮球飞向篮筐...\n");
                break;
            case 2:
                draw_kunkun("庆祝动作！");
                printf("\n 你干嘛～哎哟～\n");
                break;
        }
        
        Sleep(800);  // 控制动画速度
    }
    return 0;
}