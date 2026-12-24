<script setup lang="ts">
import { me } from '../api'
import TablePage from '../components/TablePage.vue'
</script>

<template>
  <TablePage title="Team" url="/api/members" :files="['accounts/MemberController.java', 'accounts/SignIn.java', 'accounts/Roles.java', 'accounts.as']">
    <template v-if="me?.invites" #actions>
      <RouterLink to="/team/invite" class="c8-filled scope-primary h-fingertip-m px-$m rounded-base font-600 inline-flex items-center gap-$xs no-underline">
        <span class="i-ph:user-plus" />Invite
      </RouterLink>
    </template>
  </TablePage>
</template>
