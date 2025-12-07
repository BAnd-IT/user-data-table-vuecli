<template>
    <div class="datatable">
        <div class="datatable-controls">
            <div class="datatable-controls__col">
                <label>Фильтр по возрасту:</label>
                <div class="age-filter">
                    <span>от</span>
                    <input type="range" v-model="ageFilter" min="1" max="100" step="1">
                    <span>{{ `${ageFilter} ${pluralizeYear(ageFilter)}` }} </span>
                </div>
            </div>
        </div>

        <div v-if="loading">Загрузка данных...</div>
        <div v-else-if="filteredUsers.length === 0">Нет данных, соответствующих параметрам фильтрации</div>

        <div v-else class="datatable-users">
            <table class="users-table">
                <thead class="users-table__header">
                    <tr class="users-table__header-row">
                        <th class="users-table__header-cell">Имя</th>
                        <th class="users-table__header-cell">Фамилия</th>
                        <th class="users-table__header-cell">Возраст</th>
                        <th class="users-table__header-cell">email</th>
                    </tr>
                </thead>
                <tbody class="users-table__content">
                    <tr v-for="user in filteredUsers" class="users-table__row">
                        <td class="users-table__cell">{{ user.firstName }}</td>
                        <td class="users-table__cell">{{ user.lastName }}</td>
                        <td class="users-table__cell">{{ user.age }}</td>
                        <td class="users-table__cell">{{ user.email }}</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { usersMockData } from '@/data/usersMockData.js';

const users = ref([]);
const loading = ref(true);
const ageFilter = ref(18);

const pluralizeYear = (years) => {
    const lastDigit = years % 10;
    const lastTwoDigits = years % 100;

    if (lastTwoDigits >= 11 && lastTwoDigits <= 14) {
        return 'лет';
    }

    if (lastDigit === 1) {
        return 'года';
    } else if (lastDigit >= 2 && lastDigit <= 4) {
        return 'лет';
    } else {
        return 'лет';
    }
};

const filteredUsers = computed(() => {
    return [...users.value].filter(user => user.age >= ageFilter.value);
});

onMounted(() => {
    users.value = usersMockData;
    loading.value = false;
});
</script>

<style lang="scss">
.datatable {
    display: flex;
    flex-direction: column;
    gap: 16px;

    &-controls {
        &__col {
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;

            .age-filter {
                display: flex;
                align-items: center;
                gap: 12px;
            }
        }
    }

    &-users {
        width: 100%;
        overflow-x: auto;
        white-space: nowrap;

        .users-table {
            min-width: 100%;
            border-collapse: collapse;
            table-layout: fixed;

            &__header {
                text-align: left;

                &-cell {
                    padding: 12px 16px;
                    font-weight: 600;
                }
            }

            &__row {
                border-top: 1px solid rgba(0, 0, 0, .12);

                &:nth-child(odd) {
                    background-color: #fafafa;
                }
            }

            &__cell {
                padding: 12px 16px;
                font-size: 14px;
            }
        }
    }
}
</style>