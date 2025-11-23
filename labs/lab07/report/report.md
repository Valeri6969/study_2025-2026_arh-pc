# РОССИЙСКИЙ УНИВЕРСИТЕТ ДРУЖБЫ НАРОДОВ

**Факультет физико-математических и естественных наук**  
**Кафедра прикладной информатики и теории вероятностей**

## ОТЧЕТ  
### по лабораторной работе № 7

**Дисциплина:** Архитектура компьютера  
**Студент:** Свиридов Валерий Геннадьевич  
**Группа:** НПИбд-02-25  

**МОСКВА**  
2025 г.

---

## Цель работы

Изучение команд условного и безусловного переходов. Приобретение навыков написания программ с использованием переходов. Знакомство с назначением и структурой файла листинга.

## Ход работы

### 1. Подготовка рабочего каталога

Создан каталог для программ лабораторной работы №7:

```bash
mkdir ~/work/arch-pc/lab07
cd ~/work/arch-pc/lab07
touch lab7-1.asm

###2. Программа с использованием инструкции JMP
###Создана программа lab7-1.asm с использованием безусловных переходов:

%include 'in_out.asm'

SECTION .data
msg1: DB 'Сообщение № 1',0
msg2: DB 'Сообщение № 2',0
msg3: DB 'Сообщение № 3',0

SECTION .text
GLOBAL _start
_start:
    jmp _label2

_label1:
    mov eax, msg1
    call sprintLF

_label2:
    mov eax, msg2
    call sprintLF

_label3:
    mov eax, msg3
    call sprintLF

_end:
    call quit
    
###Результат выполнения:

Сообщение № 2
Сообщение № 3

###3. Модификация программы с переходами
###Изменена программа для получения требуемой последовательности вывода:

#include 'in_out.asm'

SECTION .data
msg1: DB 'Сообщение № 1',0
msg2: DB 'Сообщение № 2',0
msg3: DB 'Сообщение № 3',0

SECTION .text
GLOBAL _start
_start:
    jmp _label3

_label1:
    mov eax, msg1
    call sprintLF
    jmp _end

_label2:
    mov eax, msg2
    call sprintLF
    jmp _label1

_label3:
    mov eax, msg3
    call sprintLF
    jmp _label2

_end:
    call quit
    
###Результат выполнения:

Сообщение № 3
Сообщение № 2
Сообщение № 1

###4. Программа поиска наибольшего числа
###Реализована программа lab7-2.asm для нахождения наибольшего из трех чисел:

#include 'in_out.asm'
section .data
msg1 db 'Введите В: ',0h
msg2 db "Наибольшее число: ",0h
A dd '20'
C dd '50'

section .bss
max resb 10
B resb 10

section .text
global _start
_start:
    mov eax, msg1
    call sprint
    mov ecx, B
    mov edx, 10
    call sread
    mov eax, B
    call atoi
    mov [B], eax
    mov ecx, [A]
    mov [max], ecx
    cmp ecx, [C]
    jg check_B
    mov ecx, [C]
    mov [max], ecx
check_B:
    mov eax, max
    call atoi
    mov [max], eax
    mov ecx, [max]
    cmp ecx, [B]
    jg fin
    mov ecx, [B]
    mov [max], ecx
fin:
    mov eax, msg2
    call sprint
    mov eax, [max]
    call iprintLF
    call quit

###Тестирование программы:

Введите В: 4
Наибольшее число: 50

Введите В: 100  
Наибольшее число: 100

###5. Работа с файлом листинга
###Создан файл листинга для анализа машинного кода:

nasm -f elf -l lab7-2.lst lab7-2.asm

###Задание для самостоятельной работы

###1. Программа нахождения наименьшего числа
###Для варианта 9 (a=24, b=98, c=15):

#include 'in_out.asm'

SECTION .data
msg db 'Наименьшее число: ',0
a dd 24
b dd 98
c dd 15

SECTION .text
GLOBAL _start
_start:
    mov eax, [a]
    mov ebx, [b]
    cmp eax, ebx
    jl compare_a_c
    mov eax, ebx
compare_a_c:
    mov ecx, [c]
    cmp eax, ecx
    jl print_result
    mov eax, ecx
print_result:
    push eax
    mov eax, msg
    call sprint
    pop eax
    call iprintLF
    call quit

###Результат: Наименьшее число: 15

###2. Программа вычисления функции f(x)
###Для варианта 9:

#include 'in_out.asm'

SECTION .data
msg_x db 'Введите x: ',0
msg_a db 'Введите a: ',0
msg_result db 'Результат f(x): ',0

SECTION .bss
x resb 10
a_val resb 10

SECTION .text
GLOBAL _start
_start:
    mov eax, msg_x
    call sprint
    mov ecx, x
    mov edx, 10
    call sread
    mov eax, x
    call atoi
    mov [x], eax
    mov eax, msg_a
    call sprint
    mov ecx, a_val
    mov edx, 10
    call sread
    mov eax, a_val
    call atoi
    mov [a_val], eax
    mov ebx, [x]
    mov ecx, [a_val]
    cmp ebx, ecx
    jg x_greater
    add ecx, ebx
    mov eax, ecx
    jmp print_result
x_greater:
    mov eax, ecx
print_result:
    push eax
    mov eax, msg_result
    call sprint
    pop eax
    call iprintLF
    call quit

###Тестирование:

Тест 1 (x=5, a=7): 12
Тест 2 (x=6, a=4): 4

###Вывод
###В ходе лабораторной работы были успешно освоены команды условного и безусловного переходов ###в ассемблере NASM. Приобретены практические навыки написания программ с использованием ###инструкций jmp, jg, jl для реализации разветвляющихся алгоритмов.
