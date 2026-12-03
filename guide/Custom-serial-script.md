Simple test setup using UI for example just offer standard OBD-II sim,
for advanced users it is possible to implement your own logic.

<img width="270" height="480" alt="Screenshot_20261016-160315_ELM327_Emulator" src="https://github.com/user-attachments/assets/8cf572ed-f7bb-42a2-b501-704d2701784e" />
<img width="270" height="480" alt="Screenshot_20261016-160247_ELM327_Emulator" src="https://github.com/user-attachments/assets/878beb24-873a-4355-9bca-b2cbc7496efa" />
<img width="270" height="480" alt="Screenshot_20261016-160330_ELM327_Emulator" src="https://github.com/user-attachments/assets/f458d64f-1aea-4dfb-958d-f1f33aab34ea" />

By default the custom serial script is in overlay mode meaning you don't have to reimplement all the elm327 behaviour (ats, vehicle commands), managed responses back up. So you can just add specific commands that you want to handle.

# Blocks purpose

## Recv
receive data from scantool

## Send
send data to the scantool

## And
wait all input and step forward only if all path succeed

## Or
at least one path succeed

## Xor
only one path succeed

## Not
step forward if path failed (eg timeout, incorrect pattern match in recv block)

## Container
does nothing except visual cosmetic

