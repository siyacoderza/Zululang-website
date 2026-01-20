# Zululang-website
This is the mini site for the Zululang Programming Language

# ZULULANG

**Ibhuku Lokufunda Ukuhlela Ngolimi LwesiZulu**  
Ulimi lokuhlela olubizwa ngokuthi Zululang – elenzelwe abantu abakhuluma isiZulu.

<p align="center">
  <img src="cover.png" alt="Zululang Book Cover" width="400"/>
</p>

**Umbhali & Umsunguli**  
Siyabonga Ngcobo

**Unyaka**  
2026

**Inguqulo (Version)**  
1.0

**Umnikazi**  
Siyabonga Ngcobo

## Isingeniso

Leli bhuku lethula ulimi lokuhlela olubizwa ngokuthi **Zululang**. Inhloso yalo ukusiza abafundi, ikakhulukazi abakhuluma isiZulu, baqonde ukuhlela (programming) ngendlela elula, esondele empilweni yabo.

UZululang **lisekelwe ePython** kodwa lonke amagama alo ayisiZulu ukuze kube lula ukufunda, ngaphandle kokudinga ukuqonda isiNgisi kahle.

## Izici Zokugqama

- Amagama esiZulu esikhundleni se-English keywords  
- Syntax elula futhi esondele empilweni yansuku zonke  
- Izifundo ezigcwele + imivuzo + izixazululo  
- Ama-mini projects (Todo App, Quiz Game, Student Manager)  
- I-VS Code extension (syntax highlighting)  
- Ukugcinwa kwamafayela, ukuphatha amaphutha, ama-modules, njll.

## Uhlu Lwezinhloko (Table of Contents)

- [Isingeniso](#isingeniso)  
- [Isifundo 01: Isingeniso](#isifundo-01)  
- [Isifundo 02: Izimo](#isifundo-02)  
- [Isifundo 03: Imijikelezo](#isifundo-03)  
- [Isifundo 04: Imisebenzi](#isifundo-04)  
- [Isifundo 05: Umbono Omkhulu](#isifundo-05)  
- [Isifundo 06: Izinhlu](#isifundo-06)  
- [Isifundo 07: Izichazimagama](#isifundo-07)  
- [Isifundo 08: Ukusebenza Namafayela](#isifundo-08)  
- [Isifundo 09: Ukuphatha Amaphutha](#isifundo-09)  
- [Isifundo 10: Ama-strings Eziphucukile](#isifundo-10)  
- [Isifundo 11: Ama-modules](#isifundo-11)  
- [Isahluko Sama-Mini Projects](#ama-mini-projects)  
- [Uhlu Lwamagama Achazayo (Glossary)](#glossary)  
- [Isiphetho Nokuhamba Phambili](#isiphetho)  

## Isingeniso

Leli bhuku lethula ulimi lokuhlela olubizwa ngokuthi Zululang. Inhloso yalo ukusiza abafundi, ikakhulukazi abakhuluma isiZulu, baqonde ukuhlela ngendlela elula, esondele empilweni yabo.

## Isifundo 01: Isingeniso

Sifunda ukuthi yini uZululang, indlela yokubonisa umbhalo (bonisa), ukusebenzisa iziguquguquki (kuba), kanye nezibalo ezilula.

```zululang
bonisa "Sawubona Mhlaba!"

## isifundo 02
Lesi sifundo sifundisa ukusebenzisa uma kanye nokuthi kungenjalo ukuze uhlelo lukwazi ukuthatha izinqumo.

uma iminyaka >= 18
    bonisa "Ungumuntu omdala"
kungenjalo
    bonisa "Usengumntwana"

## isifundo 03
Lapha sifunda ukusebenzisa ngenkathi ukuze siphinde imisebenzi izikhathi eziningi.

kuba i = 1
ngenkathi i <= 5
    bonisa i
    i = i + 1

## Isifundo 04
Imisebenzi (umsebenzi) isisiza ukuhlelela ikhodi ibe izingxenye eziphindaphindekayo nezihleleke kahle.

umsebenzi bingelela(igama)
    bonisa "Sawubona " + igama + "!"

bingelela("Siyabonga")
