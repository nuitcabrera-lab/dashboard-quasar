<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated class="bg-primary text-white">
      <q-toolbar>
        <q-btn flat dense round icon="menu" @click="toggleDrawer" />
        <q-toolbar-title>
          <q-icon name="analytics" class="q-mr-sm" />
          Dashboard de Analíticas
        </q-toolbar-title>
        <q-space />
        <q-btn flat round icon="notifications">
          <q-badge color="red" floating>3</q-badge>
        </q-btn>
        <q-avatar size="32px" class="q-ml-md">
          <img src="https://cdn.quasar.dev/img/boy-avatar.png">
        </q-avatar>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="drawer" show-if-above bordered class="bg-grey-1">
      <q-list padding>
        <q-item-label header>Navegación</q-item-label>

        <q-item clickable v-ripple to="/" exact active-class="text-primary">
          <q-item-section avatar>
            <q-icon name="dashboard" />
          </q-item-section>
          <q-item-section>Dashboard</q-item-section>
        </q-item>

        <q-item clickable v-ripple to="/ventas" active-class="text-primary">
          <q-item-section avatar>
            <q-icon name="attach_money" />
          </q-item-section>
          <q-item-section>Ventas</q-item-section>
        </q-item>

        <q-item clickable v-ripple to="/productos" active-class="text-primary">
          <q-item-section avatar>
            <q-icon name="inventory_2" />
          </q-item-section>
          <q-item-section>Productos</q-item-section>
        </q-item>

        <q-item clickable v-ripple to="/usuarios" active-class="text-primary">
          <q-item-section avatar>
            <q-icon name="people" />
          </q-item-section>
          <q-item-section>Usuarios</q-item-section>
        </q-item>

        <q-separator class="q-my-md" />

        <q-item-label header>Reportes</q-item-label>

        <q-item clickable v-ripple>
          <q-item-section avatar>
            <q-icon name="bar_chart" />
          </q-item-section>
          <q-item-section>Estadísticas</q-item-section>
        </q-item>

        <q-item clickable v-ripple>
          <q-item-section avatar>
            <q-icon name="description" />
          </q-item-section>
          <q-item-section>Informes</q-item-section>
        </q-item>
      </q-list>
    </q-drawer>

    <q-page-container class="bg-grey-2">
      <q-page padding>
        <div class="row q-col-gutter-md q-mb-md">
          <div class="col-12 col-md-6 col-lg-3">
            <q-card class="my-card">
              <q-card-section>
                <div class="text-subtitle2 text-grey">Ingresos Totales</div>
                <div class="text-h5 text-bold">${{ totalRevenue.toLocaleString() }}</div>
                <div class="row items-center q-mt-sm">
                  <q-icon name="trending_up" color="positive" size="20px" />
                  <span class="text-positive q-ml-xs">+12.5%</span>
                  <span class="text-grey-6 q-ml-xs">vs mes anterior</span>
                </div>
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12 col-md-6 col-lg-3">
            <q-card class="my-card">
              <q-card-section>
                <div class="text-subtitle2 text-grey">Pedidos</div>
                <div class="text-h5 text-bold">{{ totalOrders }}</div>
                <div class="row items-center q-mt-sm">
                  <q-icon name="trending_up" color="positive" size="20px" />
                  <span class="text-positive q-ml-xs">+8.2%</span>
                  <span class="text-grey-6 q-ml-xs">vs mes anterior</span>
                </div>
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12 col-md-6 col-lg-3">
            <q-card class="my-card">
              <q-card-section>
                <div class="text-subtitle2 text-grey">Clientes</div>
                <div class="text-h5 text-bold">1,284</div>
                <div class="row items-center q-mt-sm">
                  <q-icon name="trending_up" color="positive" size="20px" />
                  <span class="text-positive q-ml-xs">+15.3%</span>
                  <span class="text-grey-6 q-ml-xs">vs mes anterior</span>
                </div>
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12 col-md-6 col-lg-3">
            <q-card class="my-card">
              <q-card-section>
                <div class="text-subtitle2 text-grey">Productos Vendidos</div>
                <div class="text-h5 text-bold">3,421</div>
                <div class="row items-center q-mt-sm">
                  <q-icon name="trending_down" color="negative" size="20px" />
                  <span class="text-negative q-ml-xs">-2.4%</span>
                  <span class="text-grey-6 q-ml-xs">vs mes anterior</span>
                </div>
              </q-card-section>
            </q-card>
          </div>
        </div>

        <div class="row q-col-gutter-md q-mb-md">
          <div class="col-12 col-md-6">
            <q-card>
              <q-card-section>
                <div class="text-h6">Ingresos Mensuales</div>
              </q-card-section>
              <q-card-section class="chart-container">
                <apexchart type="area" height="300" :options="areaChartOptions" :series="areaSeries" />
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12 col-md-6">
            <q-card>
              <q-card-section>
                <div class="text-h6">Ventas por Categoría</div>
              </q-card-section>
              <q-card-section class="chart-container">
                <apexchart type="donut" height="300" :options="pieChartOptions" :series="pieSeries" />
              </q-card-section>
            </q-card>
          </div>
        </div>

        <div class="row q-col-gutter-md q-mb-md">
          <div class="col-12 col-md-6">
            <q-card>
              <q-card-section>
                <div class="text-h6">Pedidos por Mes</div>
              </q-card-section>
              <q-card-section>
                <apexchart type="bar" height="250" :options="barChartOptions" :series="barSeries" />
              </q-card-section>
            </q-card>
          </div>

          <div class="col-12 col-md-6">
            <q-card>
              <q-card-section>
                <div class="text-h6">Ventas por Día</div>
              </q-card-section>
              <q-card-section>
                <apexchart type="line" height="250" :options="lineChartOptions" :series="lineSeries" />
              </q-card-section>
            </q-card>
          </div>
        </div>

        <q-card>
          <q-card-section>
            <div class="text-h6">Productos Más Vendidos</div>
          </q-card-section>
          <q-card-section>
            <q-table
              :rows="topProducts"
              :columns="columns"
              row-key="name"
              flat
              bordered
            >
              <template v-slot:body-cell-revenue="props">
                <q-td :props="props" class="text-positive text-bold">
                  ${{ props.value.toLocaleString() }}
                </q-td>
              </template>
            </q-table>
          </q-card-section>
        </q-card>
      </q-page>
    </q-page-container>
  </q-layout>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import type { ApexOptions } from 'apexcharts'

const drawer = ref(false)

const toggleDrawer = () => {
  drawer.value = !drawer.value
}

const salesData = [
  { month: 'Ene', sales: 4200, orders: 35 },
  { month: 'Feb', sales: 3800, orders: 28 },
  { month: 'Mar', sales: 5100, orders: 42 },
  { month: 'Abr', sales: 4700, orders: 38 },
  { month: 'May', sales: 5800, orders: 51 },
  { month: 'Jun', sales: 6200, orders: 55 },
  { month: 'Jul', sales: 7100, orders: 62 },
  { month: 'Ago', sales: 6800, orders: 58 },
  { month: 'Sep', sales: 7500, orders: 65 },
  { month: 'Oct', sales: 8200, orders: 72 },
  { month: 'Nov', sales: 9100, orders: 78 },
  { month: 'Dic', sales: 10500, orders: 95 },
]

const totalRevenue = salesData.reduce((acc, item) => acc + item.sales, 0)
const totalOrders = salesData.reduce((acc, item) => acc + item.orders, 0)

const topProducts = ref([
  { name: 'Laptop Pro X', sales: 125, revenue: 62500 },
  { name: 'Smartphone Ultra', sales: 98, revenue: 49000 },
  { name: 'Auriculares BT', sales: 156, revenue: 23400 },
  { name: 'Smartwatch Elite', sales: 87, revenue: 26100 },
  { name: 'Tablet Mini', sales: 64, revenue: 19200 },
])

const columns = [
  { name: 'name', label: 'Producto', field: 'name', align: 'left', sortable: true },
  { name: 'sales', label: 'Unidades', field: 'sales', align: 'right', sortable: true },
  { name: 'revenue', label: 'Ingresos', field: 'revenue', align: 'right', sortable: true },
]

const areaSeries = ref([{ name: 'Ingresos', data: salesData.map(d => d.sales) }])

const areaChartOptions: ApexOptions = {
  chart: { toolbar: { show: false } },
  colors: ['#1976D2'],
  stroke: { curve: 'smooth', width: 2 },
  fill: { type: 'gradient', gradient: { shadeIntensity: 1, opacityFrom: 0.4, opacityTo: 0.1 } },
  xaxis: { categories: salesData.map(d => d.month) },
  dataLabels: { enabled: false },
  grid: { borderColor: '#f1f1f1', padding: { top: 0, bottom: 0, left: 0, right: 0 } },
  legend: { show: false },
}

const pieSeries = ref([35, 25, 20, 20])

const pieChartOptions: ApexOptions = {
  labels: ['Electrónica', 'Ropa', 'Hogar', 'Otros'],
  colors: ['#1976D2', '#26A69A', '#F2C037', '#9C27B0'],
  legend: { position: 'bottom', horizontalAlign: 'center' },
  plotOptions: { pie: { donut: { size: '75%' } } },
  grid: { padding: { top: 0, bottom: 0, left: 0, right: 0 } },
}

const barSeries = ref([{ name: 'Pedidos', data: salesData.map(d => d.orders) }])

const barChartOptions: ApexOptions = {
  chart: { toolbar: { show: false } },
  colors: ['#26A69A'],
  plotOptions: { bar: { borderRadius: 4, horizontal: false } },
  xaxis: { categories: salesData.map(d => d.month) },
  dataLabels: { enabled: false },
  grid: { borderColor: '#f1f1f1' },
}

const dailySales = [
  { day: 'Lun', sales: 1200 },
  { day: 'Mar', sales: 1800 },
  { day: 'Mié', sales: 1400 },
  { day: 'Jue', sales: 2100 },
  { day: 'Vie', sales: 2800 },
  { day: 'Sáb', sales: 3200 },
  { day: 'Dom', sales: 2500 },
]

const lineSeries = ref([{ name: 'Ventas', data: dailySales.map(d => d.sales) }])

const lineChartOptions: ApexOptions = {
  chart: { toolbar: { show: false } },
  colors: ['#F2C037'],
  stroke: { curve: 'smooth', width: 3 },
  xaxis: { categories: dailySales.map(d => d.day) },
  dataLabels: { enabled: false },
  grid: { borderColor: '#f1f1f1' },
  markers: { size: 4, colors: ['#F2C037'], strokeColors: '#fff', strokeWidth: 2 },
}
</script>

<style>
.my-card {
  border-radius: 12px;
}

.chart-container {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 0;
}
</style>