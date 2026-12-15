<template>
  <div>
    <div class="flex items-center justify-end pb-2 lg:hidden">
      <ui-dropdown :value="sortBy" :items="sortItems" small :label="$strings.LabelSortBy" class="w-44" @input="selectSort" />
      <button type="button" class="h-9 w-9 ml-1 mt-5 flex items-center justify-center text-gray-200 hover:text-white" :aria-label="sortDesc ? $strings.LabelSortDescending : $strings.LabelSortAscending" @click="setSort(sortBy)">
        <span class="material-symbols text-xl">{{ sortDesc ? 'arrow_downward' : 'arrow_upward' }}</span>
      </button>
    </div>
    <div class="text-center">
      <table id="accounts">
        <tr>
          <th v-for="col in columns" :key="col.key" :class="col.class" :aria-sort="sortBy === col.key ? (sortDesc ? 'descending' : 'ascending') : 'none'">
            <button type="button" class="inline-flex items-center hover:text-white" @click="setSort(col.key)">
              <span>{{ col.text }}</span>
              <span v-if="sortBy === col.key" class="material-symbols text-base pl-0.5">{{ sortDesc ? 'arrow_downward' : 'arrow_upward' }}</span>
            </button>
          </th>
          <th class="w-32"></th>
        </tr>
        <tr v-for="user in sortedUsers" :key="user.id" class="cursor-pointer" :class="user.isActive ? '' : 'bg-error/10!'" @click="$router.push(`/config/users/${user.id}`)">
          <td>
            <div class="flex items-center">
              <widgets-online-indicator :value="!!usersOnline[user.id]" />
              <p class="pl-2 truncate">{{ user.username }}</p>
            </div>
          </td>
          <td class="text-sm">{{ user.type }}</td>
          <td class="hidden lg:table-cell">
            <div v-if="usersOnline[user.id]?.session?.displayTitle">
              <p class="truncate text-xs">Listening: {{ usersOnline[user.id].session.displayTitle || '' }}</p>
              <p class="truncate text-xs text-gray-300">{{ getDeviceInfoString(usersOnline[user.id].session.deviceInfo) }}</p>
            </div>
            <div v-else-if="user.latestSession?.displayTitle">
              <p class="truncate text-xs">Last: {{ user.latestSession.displayTitle || '' }}</p>
              <p class="truncate text-xs text-gray-300">{{ getDeviceInfoString(user.latestSession.deviceInfo) }}</p>
            </div>
          </td>
          <td class="text-xs font-mono hidden sm:table-cell">
            <ui-tooltip v-if="user.lastSeen" direction="top" :text="$formatDatetime(user.lastSeen, dateFormat, timeFormat)">
              {{ $dateDistanceFromNow(user.lastSeen) }}
            </ui-tooltip>
          </td>
          <td class="text-xs font-mono hidden sm:table-cell">
            <ui-tooltip direction="top" :text="$formatDatetime(user.createdAt, dateFormat, timeFormat)">
              {{ $formatDate(user.createdAt, dateFormat) }}
            </ui-tooltip>
          </td>
          <td class="py-0">
            <div class="w-full flex justify-left">
              <!-- Dont show edit for non-root users -->
              <div v-if="user.type !== 'root' || userIsRoot" class="h-8 w-8 flex items-center justify-center text-white/50 hover:text-white/100 cursor-pointer" @click.stop="editUser(user)">
                <button type="button" :aria-label="$getString('ButtonUserEdit', [user.username])" class="material-symbols text-base">edit</button>
              </div>
              <div v-show="user.type !== 'root' && user.id !== currentUserId" class="h-8 w-8 flex items-center justify-center text-white/50 hover:text-error cursor-pointer" @click.stop="deleteUserClick(user)">
                <button type="button" :aria-label="$getString('ButtonUserDelete', [user.username])" class="material-symbols text-base">delete</button>
              </div>
            </div>
          </td>
        </tr>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      users: [],
      isDeletingUser: false,
      sortBy: 'createdAt',
      sortDesc: false
    }
  },
  computed: {
    currentUserId() {
      return this.$store.state.user.user.id
    },
    userIsRoot() {
      return this.$store.getters['user/getIsRoot']
    },
    usersOnline() {
      var usermap = {}
      this.$store.state.users.usersOnline.forEach((u) => (usermap[u.id] = u))
      return usermap
    },
    dateFormat() {
      return this.$store.getters['getServerSetting']('dateFormat')
    },
    timeFormat() {
      return this.$store.getters['getServerSetting']('timeFormat')
    },
    columns() {
      return [
        { key: 'username', text: this.$strings.LabelUsername, class: '' },
        { key: 'type', text: this.$strings.LabelAccountType, class: 'w-20' },
        { key: 'activity', text: this.$strings.LabelActivity, class: 'hidden lg:table-cell' },
        { key: 'lastSeen', text: this.$strings.LabelLastSeen, class: 'w-32 hidden sm:table-cell' },
        { key: 'createdAt', text: this.$strings.LabelCreatedAt, class: 'w-32 hidden sm:table-cell' }
      ]
    },
    sortItems() {
      return this.columns.map((col) => ({ text: col.text, value: col.key }))
    },
    sortedUsers() {
      const dir = this.sortDesc ? -1 : 1
      return [...this.users].sort((a, b) => {
        const valA = this.getSortValue(a)
        const valB = this.getSortValue(b)
        // Users without a value (never seen, no sessions) always go last
        if (valA === null && valB === null) return a.createdAt - b.createdAt
        if (valA === null) return 1
        if (valB === null) return -1
        if (typeof valA === 'string') return dir * valA.localeCompare(valB, undefined, { sensitivity: 'base' }) || a.createdAt - b.createdAt
        return dir * (valA - valB) || a.createdAt - b.createdAt
      })
    }
  },
  methods: {
    getSortValue(user) {
      switch (this.sortBy) {
        case 'username':
          return user.username || ''
        case 'type':
          return ['root', 'admin', 'user', 'guest'].indexOf(user.type)
        case 'activity':
          // Users listening right now sort ahead of everyone else, then by most recent session
          if (this.usersOnline[user.id]?.session) return Number.MAX_SAFE_INTEGER
          return user.latestSession?.updatedAt || null
        case 'lastSeen':
          if (this.usersOnline[user.id]) return Number.MAX_SAFE_INTEGER
          return user.lastSeen || null
        default:
          return user.createdAt
      }
    },
    setSort(key) {
      if (this.sortBy === key) {
        this.sortDesc = !this.sortDesc
      } else {
        this.sortBy = key
        // Dates and activity read best newest first, text columns A to Z
        this.sortDesc = ['activity', 'lastSeen'].includes(key)
      }
      this.saveSort()
    },
    selectSort(key) {
      if (key !== this.sortBy) this.setSort(key)
    },
    saveSort() {
      localStorage.setItem('usersTableSort', JSON.stringify({ sortBy: this.sortBy, sortDesc: this.sortDesc }))
    },
    loadSort() {
      try {
        const saved = JSON.parse(localStorage.getItem('usersTableSort') || 'null')
        if (saved && this.columns.some((col) => col.key === saved.sortBy)) {
          this.sortBy = saved.sortBy
          this.sortDesc = !!saved.sortDesc
        }
      } catch (error) {
        console.error('Failed to load users table sort', error)
      }
    },
    getDeviceInfoString(deviceInfo) {
      if (!deviceInfo) return ''
      if (deviceInfo.manufacturer && deviceInfo.model) return `${deviceInfo.manufacturer} ${deviceInfo.model}`

      return `${deviceInfo.osName || 'Unknown'} ${deviceInfo.osVersion || ''} ${deviceInfo.browserName || ''}`
    },
    deleteUserClick(user) {
      if (this.isDeletingUser) return

      const payload = {
        message: this.$getString('MessageRemoveUserWarning', [user.username]),
        callback: (confirmed) => {
          if (confirmed) {
            this.deleteUser(user)
          }
        },
        type: 'yesNo'
      }
      this.$store.commit('globals/setConfirmPrompt', payload)
    },
    deleteUser(user) {
      this.isDeletingUser = true
      this.$axios
        .$delete(`/api/users/${user.id}`)
        .then((data) => {
          if (data.error) {
            this.$toast.error(data.error)
          } else {
            this.$toast.success(this.$strings.ToastUserDeleteSuccess)
          }
        })
        .catch((error) => {
          console.error('Failed to delete user', error)
          this.$toast.error(this.$strings.ToastUserDeleteFailed)
        })
        .finally(() => {
          this.isDeletingUser = false
        })
    },
    editUser(user) {
      this.$emit('edit', user)
    },
    loadUsers() {
      this.$axios
        .$get('/api/users?include=latestSession')
        .then((res) => {
          this.users = res.users
          this.$emit('numUsers', this.users.length)
        })
        .catch((error) => {
          console.error('Failed', error)
        })
    },
    addUpdateUser(user) {
      if (!this.users) return
      var index = this.users.findIndex((u) => u.id === user.id)
      if (index >= 0) {
        this.users.splice(index, 1, user)
      } else {
        this.users.push(user)
      }
    },
    userRemoved(user) {
      this.users = this.users.filter((u) => u.id !== user.id)
    },
    init(attempts = 0) {
      if (!this.$root.socket) {
        if (attempts > 10) {
          return console.error('Failed to setup socket listeners')
        }
        setTimeout(() => {
          this.init(++attempts)
        }, 250)
        return
      }
      this.$root.socket.on('user_added', this.addUpdateUser)
      this.$root.socket.on('user_updated', this.addUpdateUser)
      this.$root.socket.on('user_removed', this.userRemoved)
    }
  },
  mounted() {
    this.loadSort()
    this.loadUsers()
    this.init()
  },
  beforeDestroy() {
    if (this.$root.socket) {
      this.$root.socket.off('user_added', this.addUpdateUser)
      this.$root.socket.off('user_updated', this.addUpdateUser)
      this.$root.socket.off('user_removed', this.userRemoved)
    }
  }
}
</script>

<style>
#accounts {
  table-layout: fixed;
  border-collapse: collapse;
  border: 1px solid #474747;
  width: 100%;
}

#accounts td,
#accounts th {
  /* border: 1px solid #2e2e2e; */
  padding: 8px 8px;
  text-align: left;
}

#accounts td.py-0 {
  padding: 0px 8px;
}

#accounts tr:nth-child(even) {
  background-color: #373838;
}

#accounts tr:nth-child(odd) {
  background-color: #2f2f2f;
}

#accounts tr:hover {
  background-color: #444;
}

#accounts th {
  font-size: 0.8rem;
  font-weight: 600;
  padding-top: 5px;
  padding-bottom: 5px;
  background-color: #272727;
}
</style>
