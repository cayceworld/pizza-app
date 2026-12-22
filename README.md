# Pizzeria App

This is the project I learned JavaScript on in 2022: a pizza shop with a menu, a cart and table booking, written in plain JavaScript without a framework.

In 2026/27 I'm coming back to it to look at my old code with fresh eyes and fix my own bugs. I use it for hands-on JavaScript practice: no AI, I write all the fixes myself.

## Known bugs

**Menu**
- [ ] The price is too high from the start: the pizza costs $20 but shows $30
- [ ] Opening one product doesn't close the previous one

**Cart**
- [ ] The options you choose are missing from the saved order
- [ ] You can send an empty order, without a phone number or address
- [ ] Nothing happens on the page after you send an order, and the cart stays full

**Booking**
- [ ] When one table is booked, all tables show as booked
- [ ] The number of people and the number of hours are swapped in the saved booking
- [ ] You can book without a phone number or address

## Clean up

- [ ] Remove `console.log` calls and commented-out code
- [ ] Fix the typo in the `componenst` folder name

## Run it

```bash
npm install
npm run watch
```

The site opens at http://localhost:3000.
