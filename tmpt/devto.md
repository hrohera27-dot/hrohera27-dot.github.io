A battery stores a lot of energy. Many real jobs ask for something different: a large power for a few seconds. In each of the seven cases below, the energy in the peak is small and the power is large. That is the reason a battery and a supercapacitor are paired, each doing the part it is suited to.

Each case has a short film that works through the physics with the numbers on screen. Every figure here is a physical law, arithmetic from a stated assumption, or a cited source.

## The seven duty cycles in one table

| Application | The peak | Energy in the peak |
|---|---|---|
| Engine cranking | 200 A at 12 V for 1 s | 2,400 J |
| Solar ramp-rate control | 200 kW for 30 s | 1.67 kWh |
| Telecom tower, generator start | 5 kW for 15 s | 20.8 Wh |
| Industrial motor start | 90 kW for 2 s | 50 Wh |
| Rail braking, one stop | 400 t from 160 km/h | 109 kWh |
| EV braking, one stop | 139 kW mean for 5 s | 0.193 kWh |
| Data-centre ride-through | 500 kW for 15 s | 2.08 kWh |

## 1. Engine cranking and start-stop

A 150 F capacitor module discharged from 14 V to 9.5 V gives E = ½ × 150 × (14² − 9.5²) = 7,931 J. One crank at 200 A and 12 V for 1 s takes 2,400 J. Battery power falls in the cold (Jaguemont et al., 2016); a capacitor stores its energy electrostatically (Burke, 2000). Test evidence in the film: CIRT report B34000, model HPP35A, 10,000 cycles at 60 °C, 20 March 2020.

{% youtube d56o97gHZjg %}

## 2. Solar ramp-rate control

A cloud edge can take about 800 kW off a 1 MW array in seconds. A grid code such as PREPA's Minimum Technical Requirements (V3, §7) limits the ramp to 10 % of rated power per minute, which is 100 kW per minute here. A store that bridges 200 kW for 30 s holds 1.67 kWh. A four-hour energy-shifting battery for the same plant holds 4,000 kWh, so the fast store is 0.04 % of that size. The film also covers what this improves for the plant: grid compliance and less curtailed energy (Marcos et al., 2014).

{% youtube wH8JVhFwk2Y %}

## 3. Telecom towers on a −48 V DC bus

The bus is −48 V DC (ETSI EN 300 132-2). The hard moments are transitions: grid loss, generator start, rectifier recovery. With an assumed 15 s generator start at 5 kW, the bridge energy is 75 kJ, or 20.8 Wh. An eight-hour outage at the same load is 40 kWh. The transition is 0.05 % of the outage energy.

{% youtube RH6jexUV6zg %}

## 4. Industrial motor starting

Direct-on-line starting current is typically 5 to 8 times full-load current (IEC 60034-12). Assume a 30 kW motor drawing a 90 kW surge for 2 s: that is 180 kJ, or 50 Wh. When a fast store supplies the transient, the battery, cables, contactors and fuses are rated for the running current.

{% youtube IIAh2Qrxp1Y %}

## 5. Rail braking and wayside storage

A 400 t train at 160 km/h (44.4 m/s) carries ½ × 400,000 × 44.4² = 394 MJ, or 109 kWh, per stop. Regenerated energy is useful when something can absorb it at that instant (González-Gil et al., 2014). A wayside store is static and trackside.

{% youtube S1tph2Vlg18 %}

## 6. EV regenerative braking: battery heat and battery life

An 1,800 kg car at 100 km/h carries 694 kJ, or 0.193 kWh. A 5 s stop is a mean of 139 kW. At 350 V that is 397 A. Heat in the pack follows P = I²R. With an assumed pack resistance of 0.1 Ω, 397 A gives 15.8 kW of heat. If a capacitor takes half the peak current, the pack sees 199 A and 3.9 kW. That is 75 % less peak heat in the cells. This is a calculation from the stated assumptions. A cooler battery ages more slowly (Waldmann et al., 2014) and has more thermal margin (Feng et al., 2018).

{% youtube YVW9N5-m37A %}

## 7. Data-centre ride-through

NFPA 110 Type 10 requires emergency power within 10 s. A 15 s design ride-through at 500 kW is 7.5 MJ, or 2.08 kWh usable. A capacitor discharged to half voltage delivers 75 % of its stored energy, so the bank stores 2.78 kWh.

{% youtube DZ4xL8ENi_k %}

## References

- Burke A. Ultracapacitors: why, how, and where is the technology. Journal of Power Sources 91 (2000) 37–50. doi:10.1016/S0378-7753(00)00485-7
- Jaguemont J, Boulon L, Dubé Y. Applied Energy 164 (2016) 99–114. doi:10.1016/j.apenergy.2015.11.034
- Marcos J, et al. Solar Energy 99 (2014) 28–35. doi:10.1016/j.solener.2013.10.037
- González-Gil A, Palacin R, Batty P, Powell JP. Energy Conversion and Management 80 (2014) 509–524. doi:10.1016/j.enconman.2014.01.060
- Cao J, Emadi A. IEEE Transactions on Power Electronics 27(1) (2012) 122–132. doi:10.1109/TPEL.2011.2151206
- Waldmann T, et al. Journal of Power Sources 262 (2014) 129–135. doi:10.1016/j.jpowsour.2014.03.112
- Feng X, et al. Energy Storage Materials 10 (2018) 246–267. doi:10.1016/j.ensm.2017.05.013
- ETSI EN 300 132-2; IEC 60034-12; NFPA 110; PREPA Minimum Technical Requirements for PV Generation Projects, V3, §7; CIRT Pune test report B34000 (2020).

## About the invention

Hybrid Power Pack: US 10,523,019 B2, with grants in India, Europe (DE/GB/CH), Japan, Canada, Mexico, Vietnam and South Africa. Inventor: Hemant Karamchand Rohera, Rohera Emerging Energies Pvt Ltd, Pune.

Hemant Karamchand Rohera is exploring licensing of his granted patents, and the research behind them, with multinational companies, directly as patent holder.

All films, and a two-page brief on the science, engineering and patents: [hemantrohera.com/hemant-rohera-videos.html](https://hemantrohera.com/hemant-rohera-videos.html)

Two-page brief (PDF): [Hybrid Power Pack two-pager](https://hemantrohera.com/media/hemant-rohera-hybrid-power-pack-two-pager.pdf)

Film production note: AI-generated cinematic shots; animated scientific diagrams; synthetic narration.
