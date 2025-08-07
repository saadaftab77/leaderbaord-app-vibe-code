<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue'
import Papa from 'papaparse'

interface LeaderboardEntry {
  Rank: string
  Name: string
  XPs: string
  Twitter: string
  Discord: string
  Image: string
}

const leaderboardData = ref<LeaderboardEntry[]>([])
const filteredData = ref<LeaderboardEntry[]>([])
const searchQuery = ref('')
const currentPage = ref(1)
const itemsPerPage = ref(10)
const isLoading = ref(true)
const sortField = ref<'Rank' | 'Name'>('Rank')
const sortDirection = ref<'asc' | 'desc'>('desc')

// Load CSV data
const loadCSVData = async () => {
  try {
    const response = await fetch('/leaderboard_data.csv')
    const csvText = await response.text()
    
    Papa.parse(csvText, {
      header: true,
      skipEmptyLines: true,
      complete: (results) => {
        console.log('CSV parsing results:', results)
        // Filter out any empty rows and ensure all required fields exist
        const validData = results.data.filter((row: any) => 
          row.Rank && row.Name && row.XPs && row.Twitter && row.Discord && row.Image
        ) as LeaderboardEntry[]
        
        leaderboardData.value = validData
        console.log('Parsed data:', leaderboardData.value)
        // Sort by rank in ascending order (1, 2, 3...)
        leaderboardData.value.sort((a, b) => parseInt(a.Rank) - parseInt(b.Rank))
        filteredData.value = [...leaderboardData.value]
        console.log('Filtered data:', filteredData.value)
        isLoading.value = false
      },
      error: (error: any) => {
        console.error('Error parsing CSV:', error)
        isLoading.value = false
      }
    })
  } catch (error) {
    console.error('Error loading CSV:', error)
    isLoading.value = false
  }
}

// Filter data based on search query
const filterData = () => {
  if (!searchQuery.value.trim()) {
    filteredData.value = [...leaderboardData.value]
  } else {
    const query = searchQuery.value.toLowerCase()
    filteredData.value = leaderboardData.value.filter(entry =>
      entry.Name.toLowerCase().includes(query)
    )
  }
  currentPage.value = 1 // Reset to first page when filtering
}

// Pagination computed properties
const totalPages = computed(() => Math.ceil(filteredData.value.length / itemsPerPage.value))
const paginatedData = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage.value
  const end = start + itemsPerPage.value
  return filteredData.value.slice(start, end)
})

// Handle search
const handleSearch = () => {
  filterData()
}

// Handle pagination
const handlePageChange = (page: number) => {
  currentPage.value = page
}

// Handle sorting
const handleSort = (field: 'Rank' | 'Name') => {
  if (sortField.value === field) {
    sortDirection.value = sortDirection.value === 'asc' ? 'desc' : 'asc'
  } else {
    sortField.value = field
    sortDirection.value = 'asc'
  }
  
  // Apply sorting
  filteredData.value.sort((a, b) => {
    let aValue: string | number
    let bValue: string | number
    
    if (field === 'Rank') {
      aValue = parseInt(a.Rank)
      bValue = parseInt(b.Rank)
    } else {
      aValue = a.Name.toLowerCase()
      bValue = b.Name.toLowerCase()
    }
    
    if (sortDirection.value === 'asc') {
      return aValue < bValue ? -1 : aValue > bValue ? 1 : 0
    } else {
      return aValue > bValue ? -1 : aValue < bValue ? 1 : 0
    }
  })
}



// Handle items per page change
const handleItemsPerPageChange = () => {
  currentPage.value = 1 // Reset to first page when changing items per page
}

// Export filtered data
const exportData = () => {
  const csv = Papa.unparse(paginatedData.value)
  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' })
  const link = document.createElement('a')
  const url = URL.createObjectURL(blob)
  link.setAttribute('href', url)
  link.setAttribute('download', 'leaderboard_export.csv')
  link.style.visibility = 'hidden'
  document.body.appendChild(link)
  link.click()
  document.body.removeChild(link)
}

onMounted(() => {
  loadCSVData()
})

// Watch for items per page changes
watch(itemsPerPage, handleItemsPerPageChange)
</script>

<template>
  <div class="space-y-6">
    <!-- Header -->
    <div>
      <h1 class="text-3xl font-bold text-gray-900">Leaderboard</h1>
      <p class="text-gray-600 mt-1">Create and manage leaderboards for your campaigns.</p>
    </div>

    <!-- Control Bar -->
    <div class="flex justify-between items-center">
      <div class="flex items-center space-x-4">
        <!-- Search Input -->
        <div class="relative">
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search by name..."
            class="pl-10 pr-4 py-2 border border-gray-300 rounded-lg text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
            @input="handleSearch"
          />
          <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
            <svg class="h-5 w-5 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
            </svg>
          </div>
        </div>
        
    
      </div>
      
      <!-- Download Button -->
      <button
        @click="exportData"
        class="flex items-center space-x-2 px-4 py-2 bg-white border border-gray-300 rounded-lg text-sm font-medium text-gray-700 hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
      >
        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 10v6m0 0l-3-3m3 3l3-3m2 8H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"></path>
        </svg>
        <span>Download</span>
      </button>
    </div>

    <!-- Leaderboard Table -->
    <div class="bg-white rounded-lg shadow border border-gray-300">
      <div v-if="isLoading" class="p-8 text-center">
        <div class="inline-block animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600"></div>
        <p class="mt-2 text-gray-600">Loading leaderboard data...</p>
      </div>
      <div v-else-if="paginatedData.length === 0" class="p-8 text-center">
        <p class="text-gray-600">No data found.</p>
      </div>
      <div v-else class="overflow-x-auto">
        <table class="min-w-full border-collapse border border-gray-300">
          <thead>
            <tr class="bg-gray-100 border-b border-gray-300">
              <th 
                @click="handleSort('Rank')"
                class="px-6 py-3 text-left text-xs font-semibold text-gray-700 uppercase tracking-wider border-r border-gray-300 cursor-pointer hover:bg-gray-50"
              >
                <div class="flex items-center space-x-1">
                  <span>Rank</span>
                  <div class="flex flex-col">
                    <svg 
                      class="w-3 h-3" 
                      :class="sortField === 'Rank' && sortDirection === 'asc' ? 'text-blue-600' : 'text-gray-400'"
                      fill="currentColor" 
                      viewBox="0 0 20 20"
                    >
                      <path fill-rule="evenodd" d="M14.707 12.707a1 1 0 01-1.414 0L10 9.414l-3.293 3.293a1 1 0 01-1.414-1.414l4-4a1 1 0 011.414 0l4 4a1 1 0 010 1.414z" clip-rule="evenodd"></path>
                    </svg>
                    <svg 
                      class="w-3 h-3" 
                      :class="sortField === 'Rank' && sortDirection === 'desc' ? 'text-blue-600' : 'text-gray-400'"
                      fill="currentColor" 
                      viewBox="0 0 20 20"
                    >
                      <path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd"></path>
                    </svg>
                  </div>
                </div>
              </th>
              <th 
                @click="handleSort('Name')"
                class="px-6 py-3 text-left text-xs font-semibold text-gray-700 uppercase tracking-wider border-r border-gray-300 cursor-pointer hover:bg-gray-50"
              >
                <div class="flex items-center space-x-1">
                  <span>Name</span>
                  <div class="flex flex-col">
                    <svg 
                      class="w-3 h-3" 
                      :class="sortField === 'Name' && sortDirection === 'asc' ? 'text-blue-600' : 'text-gray-400'"
                      fill="currentColor" 
                      viewBox="0 0 20 20"
                    >
                      <path fill-rule="evenodd" d="M14.707 12.707a1 1 0 01-1.414 0L10 9.414l-3.293 3.293a1 1 0 01-1.414-1.414l4-4a1 1 0 011.414 0l4 4a1 1 0 010 1.414z" clip-rule="evenodd"></path>
                    </svg>
                    <svg 
                      class="w-3 h-3" 
                      :class="sortField === 'Name' && sortDirection === 'desc' ? 'text-blue-600' : 'text-gray-400'"
                      fill="currentColor" 
                      viewBox="0 0 20 20"
                    >
                      <path fill-rule="evenodd" d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z" clip-rule="evenodd"></path>
                    </svg>
                  </div>
                </div>
              </th>
              <th class="px-6 py-3 text-left text-xs font-semibold text-gray-700 uppercase tracking-wider border-r border-gray-300">
                XPs
              </th>
              <th class="px-6 py-3 text-left text-xs font-semibold text-gray-700 uppercase tracking-wider border-r border-gray-300">
                Twitter
              </th>
              <th class="px-6 py-3 text-left text-xs font-semibold text-gray-700 uppercase tracking-wider">
                Discord
              </th>
            </tr>
          </thead>
          <tbody>
            <tr
              v-for="(entry, index) in paginatedData"
              :key="entry.Rank"
              :class="[
                index % 2 === 0 ? 'bg-white' : 'bg-gray-50',
                'hover:bg-gray-100 transition-colors border-b border-gray-300'
              ]"
            >
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900 border-r border-gray-300">
                {{ entry.Rank }}
              </td>
              <td class="px-6 py-4 whitespace-nowrap border-r border-gray-300">
                <div class="flex items-center">
                  <img
                    :src="entry.Image"
                    :alt="entry.Name"
                    class="h-8 w-8 rounded-full mr-2 object-cover flex-shrink-0"
                    style="max-width: 32px; max-height: 32px;"
                    @error="(event) => { const target = event.target as HTMLImageElement; target.src = 'https://via.placeholder.com/32x32/6B7280/FFFFFF?text=?' }"
                  />
                  <span class="text-sm text-gray-900">{{ entry.Name }}</span>
                </div>
              </td>
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900 border-r border-gray-300">
                {{ parseInt(entry.XPs).toLocaleString() }}
              </td>
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900 border-r border-gray-300">
                {{ entry.Twitter }}
              </td>
              <td class="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
                {{ entry.Discord }}
              </td>
            </tr>
          </tbody>
        </table>
      </div>
      

    </div>

    <!-- Pagination -->
    <div v-if="!isLoading && paginatedData.length > 0" class="flex items-center justify-between bg-white px-6 py-3 border border-gray-300 rounded-b-lg">
      <div class="flex items-center space-x-2">
        <span class="text-sm text-gray-700">Rows per page:</span>
        <select 
          v-model="itemsPerPage"
          class="px-3 py-1 border border-gray-300 rounded text-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
        >
          <option value="10">10</option>
          <option value="25">25</option>
          <option value="50">50</option>
          <option value="100">100</option>
        </select>
      </div>
      
      <div class="flex items-center space-x-2">
        <span class="text-sm text-gray-700">
          Page {{ currentPage }} of {{ totalPages }}
        </span>
        <div class="flex space-x-1">
          <button
            @click="handlePageChange(1)"
            :disabled="currentPage === 1"
            class="px-3 py-1 border border-gray-300 rounded text-sm disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          >
            &lt;&lt;
          </button>
          <button
            @click="handlePageChange(currentPage - 1)"
            :disabled="currentPage === 1"
            class="px-3 py-1 border border-gray-300 rounded text-sm disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          >
            &lt;
          </button>
          <button
            @click="handlePageChange(currentPage + 1)"
            :disabled="currentPage === totalPages"
            class="px-3 py-1 border border-gray-300 rounded text-sm disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          >
            &gt;
          </button>
          <button
            @click="handlePageChange(totalPages)"
            :disabled="currentPage === totalPages"
            class="px-3 py-1 border border-gray-300 rounded text-sm disabled:opacity-50 disabled:cursor-not-allowed hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
          >
            &gt;&gt;
          </button>
        </div>
      </div>
    </div>
  </div>
</template> 