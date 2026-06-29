#include <iostream>
#include <cstdlib>
#include <ctime>
#include <unistd.h>
#include <termios.h>

using namespace  std;

void set_echo(bool enable) {
    struct termios tty;
    tcgetattr(STDIN_FILENO, &tty);
    if (!enable) {
        tty.c_lflag &= ~ECHO; // Отключаем отображение
    } else {
        tty.c_lflag |= ECHO;  // Включаем обратно
    }
    tcsetattr(STDIN_FILENO, TCSANOW, &tty);
}

int main() {
    cout << "Добро пожаловать в игру на угадований чисел!" << endl;
    while (true) {
        cout << "Выберите режим: 1.число загадывает компьютер; 2.число загадывает друг" << endl;
        cout << "Видите номер режима: ";
        string nom;
        int num, num2, num3,num4;
        cin >> num;
        if (num == 1) {
            cout << "Выберите диапозон" << endl;
            cout << "Например 5 это диапазон от 1 до 5" << endl;
            cout << "Видиде число: ";
            cin >> num2;
            if (num2 <= 0) {
                cout << "Диапазон должен быть больше 0!" << endl;
                continue;
            }
            srand(time(NULL));
            int nam = (rand() % num2) + 1;
            cout << "Число загадано!" << endl;
            for (int i = 0; i <= 999; i++) {
                cout << "Пришло время угадывать: " << endl;
                cin >> num3;
                
                if (num3 > nam) {
                    cout << "меньше" << endl;
                } else if (num3 < nam) {
                    cout << "больше" << endl;
                } else {
                    cout << "Вы угадали!!" << endl;
                    break;
                }
            }
        } 
        else if (num == 2) {
          cout<<"Выбирите число(Друг): "<<endl;
          set_echo(false); // Выключаем видимость ввода
          cin >> num4;
          set_echo(true);  // Обязательно включаем обратно!
          cout << "Число загадано!" << endl;
          for (int i = 0; i <= 999; i++) {
                cout << "Пришло время угадывать: " << endl;
                cin >> num3;
                if (num3 > num4) {
                    cout << "меньше" << endl;
                } else if (num3 < num4) {
                    cout << "больше" << endl;
                } else {
                    cout << "Вы угадали!!" << endl;
                    break;
                }
            }
        } 
        else {cout << "Ошибка, введите 1 или 2" << endl;}
        cout<< "Вы желаете продолжить (Да/Нет)"<<endl;
        cout<< "Видите: ";
        cin >> nom;
        if(nom == "Да" || nom == "да"){
        }else if (nom == "Нет" || nom == "нет"){break;}
    }
    return 0;
}
