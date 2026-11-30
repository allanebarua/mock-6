<script setup lang="ts">
import { api } from '@/api/http'
import { useApiQuery } from '@/composables/useApiQuery'
import AsyncState from '@/components/AsyncState.vue'
import StatusBadge from '@/components/StatusBadge.vue'

const { data, error, loading, reload } = useApiQuery((signal) =>
  api.get<{ status: string }>('/actuator/health', signal),
)
</script>

<template>
  <section class="card stack">
    <h1>Assessment App</h1>
    <AsyncState :loading="loading" :error="error" @retry="reload">
      <p>
        API status:
        <StatusBadge
          :status="data?.status ?? 'UNKNOWN'"
          :tone="data?.status === 'UP' ? 'success' : 'danger'"
        />
      </p>
    </AsyncState>
  </section>
</template>
