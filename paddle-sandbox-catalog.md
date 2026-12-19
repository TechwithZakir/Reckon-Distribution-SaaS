# Paddle Sandbox catalog (created 2026-11-12)

Sandbox only. 15 products, 30 prices. Every price: no Paddle trial (the app runs the trial), quantity fixed at 1, tax category `saas`.
Annual = 10 x monthly.

| Product | Product ID | Monthly USD | Monthly price ID | Annual USD | Annual price ID |
|---|---|---|---|---|---|
| ReckonERP Distribution Basic | pro_01m783p7zy54tvvdg214kvw11g | 10 | pri_01m783p870yf1kpe2aajd4xw9v | 100 | pri_01m783p8ene1m95tsakm9jbf5m |
| ReckonERP Distribution Standard | pro_01m783p8qtckz086j76ax2sqwd | 150 | pri_01m783p8z7ytrwadcv9pzg05pz | 1500 | pri_01m783p972q4sp4cmk92453tc1 |
| ReckonERP Distribution Enterprise | pro_01m783p9fzevv6ahxeet42wycw | 100 | pri_01m783p9q3s2d77j906j7s2nhv | 1000 | pri_01m783p9ynxy2xk1kfdcgytfyh |
| ReckonERP Accounts Basic | pro_01m783pazcwva3692x2b31zv8m | 10 | pri_01m783pb89tjycdwx1pyb168wz | 100 | pri_01m783pbg2k8xnxzheckv1w6gn |
| ReckonERP Accounts Standard | pro_01m783pbs13vefqpsgembsczqg | 20 | pri_01m783pc04sprtjwvpe891mrve | 200 | pri_01m783pcd75chv7efb8w15q0rw |
| ReckonERP Accounts Enterprise | pro_01m783pcprrx6whhg8fw12begv | 50 | pri_01m783pcy3d0f21z6a1vcf51zh | 500 | pri_01m783pd5p52zrqfxdc34tm633 |
| ReckonERP HRMS Basic | pro_01m783pde8gpjegvsxps5gm3gd | 5 | pri_01m783pdncafpdfggk3sz256bx | 50 | pri_01m783pdwrkx74mpk6mmtctxn3 |
| ReckonERP HRMS Standard | pro_01m783pe71esv7c2mvv5rjt59a | 10 | pri_01m783pee3y0bxwj0gshkb9xvd | 100 | pri_01m783penb3be9m1hjvgjcpk2t |
| ReckonERP HRMS Enterprise | pro_01m783pqhv1f42dgheq76aetvj | 30 | pri_01m783pqs4mnhp05yzhvtty4mz | 300 | pri_01m783pr0ckx3b9x3byz0mt4jr |
| ReckonERP CRM Basic | pro_01m783pr8yxnnpv7rpdg38f4np | 5 | pri_01m783ps2nr9vcj4jyhqeay1t4 | 50 | pri_01m783psa95ca6j05aj1jn1mma |
| ReckonERP CRM Standard | pro_01m783psk2ery4mv63bf81y2te | 10 | pri_01m783pstasrhghmvzf6ay4eg8 | 100 | pri_01m783pt1t3jfbcrqaezbzgz5y |
| ReckonERP CRM Enterprise | pro_01m783ptcm220ayvbfhjb2ebsn | 30 | pri_01m783ptkwf9rg94ygwcjwj3h7 | 300 | pri_01m783ptv2vbpbkw39vecw77rv |
| ReckonERP Sales AI Agent Basic | pro_01m783pv3p0xcj5qk3esrwmrvh | 15 | pri_01m783pvas2zj49xyber1ag0cb | 150 | pri_01m783pvj36jy1x9k1r6q66f2g |
| ReckonERP Sales AI Agent Standard | pro_01m783pvtp1645rz9f71a33kxm | 40 | pri_01m783pw1vgj3sv51kyhnjee5r | 400 | pri_01m783pwanmvzkswcjpjhp4xd0 |
| ReckonERP Sales AI Agent Enterprise | pro_01m783pxbg703vdn4anw5ym3gg | 100 | pri_01m783pxm2wpscdzj84yjrzae7 | 1000 | pri_01m783pxvjjabrfs3209rmk5f8 |

## Other currencies

No country price overrides: they were removed on 2026-11-16. Paddle's automatic currency conversion is on for all 33
currencies in the Sandbox, so a buyer outside the US sees Paddle's converted amount in their own currency and can
change the country in checkout. Bangladesh is not a Paddle currency, so Taka customers use the BDT plans.
Example, ReckonERP Basic ($20): UK GBP 15.14, Ireland EUR 18.15, Australia AUD 29.59, Germany EUR 18.15.

## ReckonERP suite (added 2026-11-16)

| Product | Product ID | Monthly USD | Monthly price ID | Annual USD | Annual price ID |
|---|---|---|---|---|---|
| ReckonERP Suite Basic | pro_01m7hc5t5szh7aa5wy1bybdrpm | 20 | pri_01m7hc5tect31ftd7x48wbbh4d | 200 | pri_01m7hc5tqj286dbppbjpazfsxp |
| ReckonERP Suite Standard | pro_01m7hc5v2f77pb2fnqt00pwamh | 30 | pri_01m7hc5vapk59qekxxzx8aqksc | 300 | pri_01m7hc5vkx231g0a1kjcpm6q5d |
| ReckonERP Suite Enterprise | pro_01m7hc5vya2wvm2n1eben4bgn5 | 50 | pri_01m7hc5w70zepjxazdrga0k32q | 500 | pri_01m7hc5wf7np4d8skyjqc8nj59 |

Trials: the Paddle prices carry no trial; the app gives the 15 trial days.

Each product and price carries `custom_data` with `saas_module`, `tier` and (prices) `cycle`.
