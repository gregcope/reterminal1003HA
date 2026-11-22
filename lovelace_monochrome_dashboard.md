kiosk_mode:
  hide_sidebar: true
  hide_header: true
  admin_settings:
    ignore_kiosk_mode: true
views:
  - title: Main
    path: main
    type: panel
    theme: eink_mono
    cards:
      - type: grid
        square: false
        columns: 2
        cards:
          # Left Column (50%): Clock, Five Key Sensors & Two Synchronised Today Charts
          - type: vertical-stack
            cards:
              - type: markdown
                content: |
                  {% set rem = now().minute % 5 %}
                  {% set t = now() + timedelta(minutes=(5 - rem) if rem in [0, 1] else 0) %}
                  {% set mins = states('input_number.reterminal_update_interval') | int(60) %}
                  # {{ t.strftime('%H:%M') }}
                  ### {{ t.strftime('%A, %d %B %Y') }} ({{ mins }} mins)
              - type: glance
                show_state: true
                columns: 5
                entities:
                  - entity: sensor.i_9psl_temperature
                    name: Lounge
                  - entity: sensor.ruuvitag_0440_temperature
                    name: Outside
                  - entity: sensor.xiamo_6_temperature
                    name: Garage
                  - entity: sensor.ecodan_ashp_dhw_temperature
                    name: DHW
                  - entity: sensor.living_room_reterminal_e1003_battery_level
                    name: Screen
              - type: custom:apexcharts-card
                header:
                  show: true
                  title: Today's Power (W)
                  show_states: false
                graph_span: 24h
                span:
                  start: day
                yaxis:
                  - id: power
                    min: 0
                    max: auto
                    apex_config:
                      forceNiceScale: true
                      decimalsInFloat: 0
                      title:
                        text: Grid / ASHP (W)
                        style:
                          color: '#000000'
                          fontSize: 10px
                      labels:
                        style:
                          colors: '#000000'
                          fontSize: 10px
                  - id: solar
                    opposite: true
                    min: 0
                    max: auto
                    apex_config:
                      forceNiceScale: true
                      decimalsInFloat: 0
                      title:
                        text: Solar (W)
                        style:
                          color: '#444444'
                          fontSize: 10px
                      labels:
                        style:
                          colors: '#444444'
                          fontSize: 10px
                apex_config:
                  chart:
                    type: line
                    width: '100%'
                    height: 215
                    animations:
                      enabled: false
                  stroke:
                    width: 2
                  grid:
                    borderColor: '#cccccc'
                    strokeDashArray: 3
                  xaxis:
                    labels:
                      style:
                        colors: '#000000'
                        fontSize: 10px
                  legend:
                    show: true
                    position: bottom
                    fontSize: 10px
                    labels:
                      colors: '#000000'
                series:
                  - entity: sensor.grid_power
                    yaxis_id: power
                    name: Grid
                    color: '#000000'
                    stroke_dash: 0
                    curve: smooth
                    extend_to: now
                    group_by:
                      func: avg
                      duration: 10min
                  - entity: sensor.solar_shellypmminig3_1_shellypmminig3_solar_power_positive
                    yaxis_id: solar
                    name: Solar
                    color: '#444444'
                    stroke_dash: 6
                    curve: smooth
                    extend_to: now
                    group_by:
                      func: avg
                      duration: 10min
                  - entity: sensor.heat_pump_power
                    yaxis_id: power
                    name: ASHP
                    color: '#777777'
                    stroke_dash: 2
                    curve: smooth
                    extend_to: now
                    group_by:
                      func: avg
                      duration: 10min
              - type: custom:apexcharts-card
                header:
                  show: true
                  title: Today's Temperatures (°C)
                  show_states: false
                graph_span: 24h
                span:
                  start: day
                yaxis:
                  - id: lounge
                    min: auto
                    max: auto
                    apex_config:
                      forceNiceScale: true
                      decimalsInFloat: 1
                      title:
                        text: Lounge (°C)
                        style:
                          color: '#000000'
                          fontSize: 10px
                      labels:
                        style:
                          colors: '#000000'
                          fontSize: 10px
                  - id: outside
                    opposite: true
                    min: auto
                    max: auto
                    apex_config:
                      forceNiceScale: true
                      decimalsInFloat: 1
                      title:
                        text: Outside (°C)
                        style:
                          color: '#555555'
                          fontSize: 10px
                      labels:
                        style:
                          colors: '#555555'
                          fontSize: 10px
                apex_config:
                  chart:
                    type: line
                    width: '100%'
                    height: 215
                    animations:
                      enabled: false
                  stroke:
                    width: 2.5
                  grid:
                    borderColor: '#cccccc'
                    strokeDashArray: 3
                  xaxis:
                    labels:
                      style:
                        colors: '#000000'
                        fontSize: 10px
                  legend:
                    show: true
                    position: bottom
                    fontSize: 10px
                    labels:
                      colors: '#000000'
                series:
                  - entity: sensor.i_9psl_temperature
                    yaxis_id: lounge
                    name: Lounge
                    color: '#000000'
                    stroke_dash: 0
                    curve: smooth
                    extend_to: now
                    group_by:
                      func: avg
                      duration: 15min
                  - entity: sensor.ruuvitag_0440_temperature
                    yaxis_id: outside
                    name: Outside
                    color: '#555555'
                    stroke_dash: 5
                    curve: smooth
                    extend_to: now
                    group_by:
                      func: avg
                      duration: 15min

          # Right Column (50%): Weather Forecast & Symmetrical Four-Column Data Table
          - type: vertical-stack
            cards:
              - type: weather-forecast
                entity: weather.forecast_home
                name: Weather Forecast
                show_current: true
                show_forecast: true
                forecast_type: daily
              - type: markdown
                content: |
                  {% set s_val = states('sensor.shellypmminig3_daily_energy_produced_pos') | float(0) %}
                  {% set s_unit = state_attr('sensor.shellypmminig3_daily_energy_produced_pos', 'unit_of_measurement') or 'Wh' %}
                  {% set s_kwh = (s_val / 1000.0) if s_unit == 'Wh' else s_val %}
                  {% set y_cost = states('sensor.octopus_energy_electricity_19l3396601_2000016825050_previous_accumulative_cost') %}
                  {% set y_unit = state_attr('sensor.octopus_energy_electricity_19l3396601_2000016825050_previous_accumulative_cost', 'unit_of_measurement') or '' %}
                  {% set ys_val = state_attr('sensor.solar_shellypmminig3_1_solar_daily_energy', 'last_period') | float(0) %}
                  {% set ys_unit = state_attr('sensor.solar_shellypmminig3_1_solar_daily_energy', 'unit_of_measurement') or 'kWh' %}
                  {% set ys_kwh = (ys_val / 1000.0) if ys_unit == 'Wh' else ys_val %}
                  {% set tod = states('input_select.e1003_time_of_day') %}
                  {% set mins = states('input_number.reterminal_update_interval') | int(60) %}
                  {% if tod == 'morning' %}
                    {% set mode_label = '🌅 Morning (07:00–10:00)' %}
                    {% set mode_detail = 'Every ' ~ mins ~ ' min' %}
                  {% elif tod == 'day' %}
                    {% set mode_label = '☀️ Daytime (10:00–17:00)' %}
                    {% set mode_detail = 'Every ' ~ mins ~ ' min' %}
                  {% elif tod == 'evenings' %}
                    {% set mode_label = '🌆 Evening (17:00–23:00)' %}
                    {% set mode_detail = 'Every ' ~ mins ~ ' min' %}
                  {% else %}
                    {% set mode_label = '🌙 Night (23:00–07:00)' %}
                    {% set mode_detail = 'Green button wake' %}
                  {% endif %}
                  {% set ns = namespace(low=[]) %}
                  {% for s in states.sensor if (s.attributes.device_class | default('') == 'battery' or '_battery' in s.entity_id) and 'ef_60037' not in s.entity_id and s.state not in ['unknown', 'unavailable'] and (s.state | float(100)) < 15 %}
                    {% set ns.low = ns.low + [(s.name | replace(' Battery Level', '') | replace(' Battery', '')) ~ ' (' ~ (s.state | int) ~ '%)'] %}
                  {% endfor %}
                  {% set low_batt = ns.low | join(', ') if ns.low | length > 0 else 'None' %}
                  <table style="display:table; width:100%; table-layout:fixed; border-collapse:collapse; font-size:13px;">
                    <colgroup>
                      <col style="width:24.5%;">
                      <col style="width:24.5%;">
                      <col style="width:2%;">
                      <col style="width:24.5%;">
                      <col style="width:24.5%;">
                    </colgroup>
                    <tr>
                      <th colspan="2" style="text-align:left; border:1px solid #000; padding:6px 7px; background:#efefef;"><strong>Today's Energy &amp; Tariff</strong></th>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <th colspan="2" style="text-align:left; border:1px solid #000; padding:6px 7px; background:#efefef;"><strong>Storage &amp; Solar Peak</strong></th>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Grid Used</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.2f' | format(states('sensor.garage_grid_daily_energy_produced') | float(0)) }} kWh</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">EcoFlow Battery</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ states('sensor.ef_60037_battery_level') }}%</strong></td>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Solar Generated</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.2f' | format(s_kwh) }} kWh</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Forecast Today / Tmw</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.2f' | format(states('sensor.energy_production_today') | float(0)) }} / {{ '%.2f' | format(states('sensor.energy_production_tomorrow') | float(0)) }} kWh</strong></td>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Today's CoP</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.2f' | format(states('sensor.ecodan_ashp_total_cop_today') | float(0)) }}</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Peak Solar Time</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ as_timestamp(states('sensor.power_highest_peak_time_today')) | timestamp_custom('%H:%M', true, 'N/A') }}</strong></td>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">ASHP Heat / DHW</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.2f' | format(states('sensor.greg_cope_daily_heating_energy_consumed') | float(0)) }} / {{ '%.2f' | format(states('sensor.greg_cope_daily_hot_water_energy_consumed') | float(0)) }} kWh</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <th colspan="2" style="text-align:left; border:1px solid #000; padding:6px 7px; background:#efefef;"><strong>MVHR</strong></th>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Tank Top / Bottom</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.1f' | format(states('sensor.top_of_tank') | float(0)) }} / {{ '%.1f' | format(states('sensor.bottom_of_tank') | float(0)) }} °C</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Supply Temp</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ states('sensor.loft_mvhr_monitor_supply_temperature') }} °C</strong></td>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">ASHP Fault / Defrost</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ states('sensor.ecodan_ashp_fault_code') }} / {{ states('sensor.ecodan_ashp_defrost') }}</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Extract Temp</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ states('sensor.loft_mvhr_monitor_extract_temperature') }} °C</strong></td>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Current Rate</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.1f' | format(states('sensor.octopus_energy_electricity_19l3396601_2000016825050_current_rate') | float(0) * 100) }}p</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Lounge CO₂ / RH / PM2.5</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ states('sensor.i_9psl_carbon_dioxide') | int(0) }} ppm / {{ '%.0f' | format(states('sensor.i_9psl_humidity') | float(0)) }}% / {{ '%.1f' | format(states('sensor.i_9psl_pm2_5') | float(0)) }} µg</strong></td>
                    </tr>
                    <tr>
                      <th colspan="2" style="text-align:left; border:1px solid #000; padding:6px 7px; background:#efefef;"><strong>Yesterday's Energy</strong></th>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Kitchen CO₂ / RH / PM2.5</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ states('sensor.awair_element_59410_carbon_dioxide') | int(0) }} ppm / {{ '%.0f' | format(states('sensor.awair_element_59410_humidity') | float(0)) }}% / {{ '%.1f' | format(states('sensor.awair_element_59410_pm2_5') | float(0)) }} µg</strong></td>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Grid Used</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.2f' | format(states('sensor.octopus_energy_electricity_19l3396601_2000016825050_previous_accumulative_consumption') | float(0)) }} kWh</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Master CO₂ / RH / PM2.5</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ states('sensor.i_9psl_carbon_dioxide_2') | int(0) }} ppm / {{ '%.0f' | format(states('sensor.i_9psl_humidity_2') | float(0)) }}% / {{ '%.1f' | format(states('sensor.i_9psl_pm2_5_2') | float(0)) }} µg</strong></td>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Solar Generated</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.2f' | format(ys_kwh) }} kWh</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Outside CO₂ / RH / PM2.5</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ states('sensor.o_1pst_carbon_dioxide') | int(0) }} ppm / {{ '%.0f' | format(states('sensor.o_1pst_humidity') | float(0)) }}% / {{ '%.1f' | format(states('sensor.o_1pst_pm2_5') | float(0)) }} µg</strong></td>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Yesterday's CoP</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ '%.2f' | format(states('sensor.ecodan_ashp_total_cop_yesterday') | float(0)) }}</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <th colspan="2" style="text-align:left; border:1px solid #000; padding:6px 7px; background:#efefef;"><strong>Schedule Mode</strong></th>
                    </tr>
                    <tr>
                      <td style="border:1px solid #000; padding:6px 7px;">Total Cost</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ ('£' ~ ('%.2f' | format(y_cost | float(0)))) if y_unit == 'GBP' else (y_cost ~ ' ' ~ y_unit) }}</strong></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Active Window</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ mode_label }}</strong></td>
                    </tr>
                    <tr>
                      <td style="border:none;"></td>
                      <td style="border:none;"></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Refresh Rate</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ mode_detail }}</strong></td>
                    </tr>
                    <tr>
                      <td style="border:none;"></td>
                      <td style="border:none;"></td>
                      <td style="border-top:none; border-bottom:none;"></td>
                      <td style="border:1px solid #000; padding:6px 7px;">Low Batteries</td>
                      <td style="border:1px solid #000; padding:6px 7px;"><strong>{{ low_batt }}</strong></td>
                    </tr>
                  </table>
