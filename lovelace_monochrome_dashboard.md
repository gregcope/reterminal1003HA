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
                  {% set tod = states('input_select.e1003_time_of_day') %}
                  {% set mode = {'morning': 'Morning', 'day': 'Day', 'evenings': 'Evening', 'night': 'Night'}.get(tod, tod | title) %}
                  {% set now_m = t.hour * 60 + t.minute %}
                  {% set next_m = (((now_m // mins) + 1) * mins) % 1440 %}
                  {% if is_state('input_boolean.eink_reterminal_enable_activehours', 'on') %}
                    {% set s_parts = states('input_datetime.eink_reterminal_enable_activehours_start').split(':') %}
                    {% set e_parts = states('input_datetime.eink_reterminal_enable_activehours_end').split(':') %}
                    {% set start_m = (s_parts[0] | int(7)) * 60 + (s_parts[1] | int(0)) if s_parts | length >= 2 else 420 %}
                    {% set end_m = (e_parts[0] | int(23)) * 60 + (e_parts[1] | int(0)) if e_parts | length >= 2 else 1380 %}
                    {% if start_m != end_m %}
                      {% set allowed = (next_m >= start_m and next_m < end_m) if start_m < end_m else (next_m >= start_m or next_m < end_m) %}
                      {% if not allowed %}
                        {% set next_m = start_m %}
                      {% endif %}
                    {% endif %}
                  {% endif %}
                  {% set next_str = '%02d:%02d' | format(next_m // 60, next_m % 60) %}
                  # {{ t.strftime('%H:%M') }} {{ t.strftime('%A, %d %B %Y') }}
                  <font size="3">{{ mins }} mins, {{ mode }} mode, next update {{ next_str }}</font>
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
                      labels:
                        style:
                          colors: '#444444'
                          fontSize: 10px
                apex_config:
                  chart:
                    type: line
                    width: 485
                    height: 172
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
                  - entity: sensor.garage_grid_power
                    yaxis_id: power
                    name: Grid
                    color: '#000000'
                    stroke_dash: 0
                    curve: smooth
                    extend_to: now
                    group_by:
                      func: avg
                      duration: 10min
                  - entity: sensor.garage_ac_tied_solar_power
                    yaxis_id: solar
                    name: Solar
                    color: '#444444'
                    stroke_dash: 6
                    curve: smooth
                    extend_to: now
                    group_by:
                      func: avg
                      duration: 10min
                  - entity: sensor.garage_heat_pump_power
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
                      labels:
                        style:
                          colors: '#555555'
                          fontSize: 10px
                apex_config:
                  chart:
                    type: line
                    width: 485
                    height: 172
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
                  {% set s_val = states('sensor.garage_ac_tied_solar_ac_grid_tied_energy_today') | float(0) %}
                  {% set s_unit = state_attr('sensor.garage_ac_tied_solar_ac_grid_tied_energy_today', 'unit_of_measurement') or 'Wh' %}
                  {% set s_kwh = (s_val / 1000.0) if s_unit == 'Wh' else s_val %}
                  {% set y_cost = states('sensor.octopus_energy_electricity_19l3396601_2000016825050_previous_accumulative_cost') %}
                  {% set y_unit = state_attr('sensor.octopus_energy_electricity_19l3396601_2000016825050_previous_accumulative_cost', 'unit_of_measurement') or '' %}
                  {% set ys_val = state_attr('sensor.garage_ac_tied_solar_ac_grid_tied_energy_today', 'last_period') | float(0) | abs %}
                  {% set ys_unit = state_attr('sensor.garage_ac_tied_solar_ac_grid_tied_energy_today', 'unit_of_measurement') or 'kWh' %}
                  {% set ys_kwh = (ys_val / 1000.0) if ys_unit == 'Wh' else ys_val %}
                  {% set ns = namespace(low=[]) %}
                  {% for s in states.sensor if (s.attributes.device_class | default('') == 'battery' or '_battery' in s.entity_id) and 'dynamic_ess_target_soc' not in s.entity_id and (s.attributes.unit_of_measurement | default('')) == '%' and s.state not in ['unknown', 'unavailable'] and (s.state | float(100)) < 15 %}
                    {% set ns.low = ns.low + [(s.name | replace(' Battery Level', '') | replace(' Battery', '')) ~ ' (' ~ (s.state | int) ~ '%)'] %}
                  {% endfor %}
                  {% set low_batt = ns.low | join(', ') if ns.low | length > 0 else 'None' %}
                  <table width="100%" style="width:100%; table-layout:fixed; border-collapse:collapse; box-sizing:border-box; font-size:11px; line-height:1.05;">
                    <colgroup>
                      <col width="23%" style="width:23%;">
                      <col width="21%" style="width:21%;">
                      <col width="27%" style="width:27%;">
                      <col width="29%" style="width:29%;">
                    </colgroup>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Grid Used</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(states('sensor.garage_grid_grid_daily_energy') | float(0)) }} kWh</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Battery</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ states('sensor.garage_ogp_energy_store_charge') }}%</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Solar</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(s_kwh) }} kWh</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Solar Forecast</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(states('sensor.energy_production_today') | float(0)) }} kWh</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Today's CoP</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(states('sensor.ecodan_ashp_total_cop_today') | float(0)) }}</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Solar Tmw</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(states('sensor.energy_production_tomorrow') | float(0)) }} kWh</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Current Rate</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.1f' | format(states('sensor.octopus_energy_electricity_19l3396601_2000016825050_current_rate') | float(0) * 100) }}p</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Peak Solar</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ as_timestamp(states('sensor.power_highest_peak_time_today'), none) | timestamp_custom('%H:%M', true, 'N/A') }}</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Grid Yday</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(states('sensor.octopus_energy_electricity_19l3396601_2000016825050_previous_accumulative_consumption') | float(0)) }} kWh</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">MVHR Supply</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.0f' | format(states('sensor.loft_mvhr_monitor_supply_temperature') | float(0)) }} °C</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Solar Yday</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(ys_kwh) }} kWh</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">MVHR Extract</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.0f' | format(states('sensor.loft_mvhr_monitor_extract_temperature') | float(0)) }} °C</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">ASHP Heat, DHW</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(states('sensor.greg_cope_daily_heating_energy_consumed') | float(0)) }}, {{ '%.2f' | format(states('sensor.greg_cope_daily_hot_water_energy_consumed') | float(0)) }} kWh</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Lounge CO₂, RH, PM, T</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ states('sensor.i_9psl_carbon_dioxide') | int(0) }}ppm, {{ '%.0f' | format(states('sensor.i_9psl_humidity') | float(0)) }}%, {{ '%.1f' | format(states('sensor.i_9psl_pm2_5') | float(0)) }}µg, {{ '%.0f' | format(states('sensor.i_9psl_temperature') | float(0)) }}°C</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Tank Top, Bottom</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.0f' | format(states('sensor.top_of_tank') | float(0)) }}, {{ '%.0f' | format(states('sensor.bottom_of_tank') | float(0)) }} °C</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Kitchen CO₂, RH, PM, T</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ states('sensor.awair_element_59410_carbon_dioxide') | int(0) }}ppm, {{ '%.0f' | format(states('sensor.awair_element_59410_humidity') | float(0)) }}%, {{ '%.1f' | format(states('sensor.awair_element_59410_pm2_5') | float(0)) }}µg, {{ '%.0f' | format(states('sensor.awair_element_59410_temperature') | float(0)) }}°C</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">ASHP Fault, Defrost</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ states('sensor.ecodan_ashp_fault_code') }}, {{ states('sensor.ecodan_ashp_defrost') }}</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Bedroom CO₂, RH, PM, T</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ states('sensor.i_9psl_carbon_dioxide_2') | int(0) }}ppm, {{ '%.0f' | format(states('sensor.i_9psl_humidity_2') | float(0)) }}%, {{ '%.1f' | format(states('sensor.i_9psl_pm2_5_2') | float(0)) }}µg, {{ '%.0f' | format(states('sensor.i_9psl_temperature_2') | float(0)) }}°C</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">COP Yday</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ '%.2f' | format(states('sensor.ecodan_ashp_total_cop_yesterday') | float(0)) }}</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Outside CO₂, RH, PM, T</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ states('sensor.o_1pst_carbon_dioxide') | int(0) }}ppm, {{ '%.0f' | format(states('sensor.o_1pst_humidity') | float(0)) }}%, {{ '%.1f' | format(states('sensor.o_1pst_pm2_5') | float(0)) }}µg, {{ '%.0f' | format(states('sensor.o_1pst_temperature') | float(0)) }}°C</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Total Cost</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ ('£' ~ ('%.2f' | format(y_cost | float(0)))) if y_unit == 'GBP' else (y_cost ~ ' ' ~ y_unit) }}</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">Low Batteries</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>{{ low_batt }}</strong></td>
                    </tr>
                    <tr>
                      <td width="23%" style="width:23%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">&lt;spare&gt;</td>
                      <td width="21%" style="width:21%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>&lt;spare&gt;</strong></td>
                      <td width="27%" style="width:27%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;">&lt;spare&gt;</td>
                      <td width="29%" style="width:29%; border:1px solid #000; padding:1px 3px; overflow-wrap:break-word;"><strong>&lt;spare&gt;</strong></td>
                    </tr>
                  </table>
