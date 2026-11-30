# Preliminary Electrical Load Calculation

## Known quantities
| Load | Quantity | W per item | Total W |
|---|---:|---:|---:|
| Kos socket allocation | 3 | 600 | 1,800 |
| Espresso machine | 1 | 1,500–2,000 | 1,500–2,000 |

Subtotal kategori di atas = **3.300–3.800 W** jika semuanya digunakan bersamaan. **Bukan total beban bangunan**: AC, lampu, pompa, kipas, kulkas, laundry dan beban lain belum masuk.

## Calculation method
- `P_installed = SUM(quantity_i * W_input_i)`
- `S_i ≈ P_i / PF_i` dalam VA (estimasi untuk beban AC dengan PF diketahui)
- `I_i ≈ S_i / V_LN` dalam A untuk rangkaian satu fase
- `P_demand = SUM(P_i * demand_factor_i)`; faktor demand harus dijustifikasi.

Contoh **ilustratif**, asumsi 230 V dan PF 0,9: beban aktif 600 W menghasilkan ~667 VA dan ~2,90 A. Ini bukan pemilihan MCB atau kabel final.

Daya PLN 1.300 VA harus dibandingkan dengan estimasi apparent demand dan pola simultanitas, bukan dengan W tanpa memperhitungkan PF.
