<template>
  <div class="">

    <el-tabs
      v-model="activeName"
      style="margin-top:15px;"
      type="border-card"
    >
      <el-tab-pane
        key="Population"
        label="Population Chart"
        name="Population"
      >

        <keep-alive>
          <population-chart
            v-if="activeName=='Population'"
            :params="params"
            :role="role"
            type="Population"
          />
        </keep-alive>

      </el-tab-pane>
      <el-tab-pane
        key="Admission"
        label="Admission Chart"
        name="Admission"
      >

        <keep-alive>
          <admission-chart
            v-if="activeName=='Admission'"
            :params="params"
            :role="role"
            type="Admission"
          />
        </keep-alive>

      </el-tab-pane>
      <el-tab-pane
        key="Academic"
        label="Academic Performance"
        name="Academic"
      >
        <keep-alive>
          <academic-performance
            v-if="activeName=='Academic'"
            :params="params"
            type="Academic"
          />
        </keep-alive>

      </el-tab-pane>
      <el-tab-pane
        key="Attendance"
        label="Attendance Chart"
        name="Attendance"
      >
        <keep-alive>
          <attendance-chart
            v-if="activeName=='Attendance'"
            :params="params"
            type="Attendance"
          />
        </keep-alive>
      </el-tab-pane>
    </el-tabs>

  </div>
</template>
<script>

import PopulationChart from './charts/PopulationChart.vue'
import AdmissionChart from './charts/AdmissionChart.vue'
import AttendanceChart from '../../../attendance/partials/all_attendance'
import AcademicPerformance from './charts/AcademicPerformance.vue'

export default {
  components: {
    PopulationChart, AdmissionChart, AcademicPerformance, AttendanceChart,
  },
  props: {
    params: {
      type: Object,
      default: () => ({}),
    },
  },
  data() {
    return {

      role: 'commissioner',
      activeName: 'Population',

    }
  },

}
</script>
