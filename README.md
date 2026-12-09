# Labirinto Inclinável (Arduino Uno)

Labirinto em MDF montado num cardã de dois eixos, inclinado por dois servos
MG90S e controlado por um joystick. Ao chegar ao fim, um LED acende, o buzzer
apita e o LCD mostra o tempo. O melhor tempo fica salvo na EEPROM.

## Estrutura do repositório

```
firmware/labirinto_arduino/labirinto_arduino.ino   programa completo, com LCD I2C
firmware/labirinto_arduino_sem_lcd/labirinto_arduino_sem_lcd.ino   mesma logica, sem LCD (avisos no Monitor Serial)
testes/teste_joystick_lcd/teste_joystick_lcd.ino   testa joystick e LCD
testes/teste_servos/teste_servos.ino               testa os dois servos
```

A pasta de cada sketch tem o mesmo nome do arquivo `.ino`, como a Arduino IDE exige.

## Versao com e sem LCD

- Com LCD: use `labirinto_arduino` (precisa da biblioteca LiquidCrystal I2C).
- Sem LCD: use `labirinto_arduino_sem_lcd`. Os avisos e o tempo saem no
  Monitor Serial a 9600, e o buzzer e o LED continuam avisando largada e chegada.

## Bibliotecas

- `Servo` e `EEPROM` e `Wire`: já vêm com a IDE.
- `LiquidCrystal I2C` (autor Frank de Brabander), só na versão com LCD: instale
  pelo Gerenciador de Bibliotecas. Não confunda com a `LiquidCrystal` comum.

## Ligações

| Componente | Arduino |
|---|---|
| Joystick VRx | A0 |
| Joystick VRy | A1 |
| Joystick SW | D2 |
| Sensor de chegada | D3 |
| Sensor de largada | D4 |
| Botão de reset do recorde | D5 |
| LED | D7 |
| Buzzer ativo | D8 |
| Servo X (sinal) | D9 |
| Servo Y (sinal) | D10 |
| LCD I2C SDA / SCL | A4 / A5 |

Joystick e LCD: +5V e GND do Arduino.

**Servos:** o ideal é uma fonte de 5 V (mínimo 2 A) com o GND ligado ao GND do
Arduino. Alimentando só pelo USB do notebook, ligue os servos ao 5V do Arduino
com um capacitor de 470 a 1000 µF entre 5V e GND, perto deles (perna + no 5V).
Se o Arduino reiniciar, use um segundo cabo USB só para os servos, com o GND em
comum. Sempre ligue o GND dos servos ao GND do Arduino.

## Ajustes no código

Ficam no início do `labirinto_arduino.ino`:

- `CENTRO_X`, `CENTRO_Y`: ângulo com o tabuleiro nivelado (padrão 90).
- `CURSO_MAX`: quanto o servo gira para cada lado (8 graus). Não passe disso.
- `INVERTE_X`, `INVERTE_Y`: inverta se o tabuleiro inclinar para o lado errado.
- `ZONA_MORTA`, `SUAVIZACAO`: sensibilidade do joystick.
- `USA_SENSOR_LARGADA`: `false` faz o cronômetro começar ao apertar o botão.
- Endereço do LCD: `0x27`. Se a tela ficar vazia, troque para `0x3F`.

## Como testar, em ordem

1. `teste_joystick_lcd`: LCD mostra X, Y e o botão. Parado, X e Y ficam perto de 512.
2. `teste_servos`: servos vão ao centro e depois fazem -8° a +8°. Faça isso
   antes de prender os braços.
3. `labirinto_arduino`: programa completo.

## Envio para a placa

Placa: Arduino Uno. Se o envio falhar com `not in sync` ou
`programmer is not responding`, desligue tudo dos pinos 0 e 1, tente outra
entrada USB e aperte o RESET quando a IDE mostrar "Uploading". Em Linux,
é preciso permissão na porta serial (grupo `dialout`).

## Estado do projeto

O código compilou na Arduino IDE 2.3.11 e os testes de joystick, LCD e
servos funcionaram na bancada. O projeto completo, com servos presos à
estrutura, ainda não foi testado. Os cortes a laser e o desenho mecânico
foram verificados só por cálculo e desenho, não montados fisicamente.
