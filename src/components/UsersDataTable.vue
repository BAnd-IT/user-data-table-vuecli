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
                        <th class="users-table__header-cell users-table__header-cell--photo">Фото</th>
                        <th class="users-table__header-cell">Имя</th>
                        <th class="users-table__header-cell">Фамилия</th>
                        <th class="users-table__header-cell">Возраст</th>
                        <th class="users-table__header-cell">email</th>
                    </tr>
                </thead>
                <tbody class="users-table__content">
                    <tr v-for="(user, index) in filteredUsers" :key="index" class="users-table__row">
                        <td class="users-table__cell users-table__cell--avatar">
                            <div class="user-avatar"
                                :style="{ 'backgroundColor': getAvatarColor(user.firstName, user.lastName) }">
                                <img v-if="user.photo" :src="user.photo"
                                    :alt="getInitials(user.firstName, user.lastName)" />
                                <div v-else class="user-avatar__initials">
                                    <div>{{ getInitials(user.firstName, user.lastName) }}</div>
                                </div>

                                <div class="user-avatar__actions">
                                    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                                        <title>camera-outline</title>
                                        <path
                                            d="M20,4H16.83L15,2H9L7.17,4H4A2,2 0 0,0 2,6V18A2,2 0 0,0 4,20H20A2,2 0 0,0 22,18V6A2,2 0 0,0 20,4M20,18H4V6H8.05L9.88,4H14.12L15.95,6H20V18M12,7A5,5 0 0,0 7,12A5,5 0 0,0 12,17A5,5 0 0,0 17,12A5,5 0 0,0 12,7M12,15A3,3 0 0,1 9,12A3,3 0 0,1 12,9A3,3 0 0,1 15,12A3,3 0 0,1 12,15Z" />
                                    </svg>
                                </div>
                            </div>
                        </td>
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

const getInitials = (firstName, lastName) => {
    return `${firstName.charAt(0)}${lastName.charAt(0)}`.toUpperCase();
};

const getAvatarColor = (firstName, lastName) => {
    const initials = getInitials(firstName, lastName);

    let hash = 0;
    for (let i = 0; i < initials.length; i++) {
        hash = initials.charCodeAt(i) + ((hash << 5) - hash);
    }

    const hue = Math.abs(hash) % 360;

    const saturation = 60 + Math.abs(hash % initials.length) % 30;
    const lightness = 40 + Math.abs(hash % 3) * 15;

    return `hsl(${hue}, ${saturation}%, ${lightness}%)`;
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

                &--avatar {
                    padding: 8px;
                    width: 60px;

                    .user-avatar {
                        position: relative;
                        display: flex;
                        justify-content: center;
                        align-items: center;
                        width: 52px;
                        height: 52px;
                        border-radius: 50%;
                        overflow: hidden;
                        user-select: none;

                        img {
                            width: 100%;
                            height: 100%;
                            object-fit: cover;
                        }

                        &__initials {
                            font-size: 20px;
                            font-weight: 600;
                            color: #ffffff99;
                        }

                        &__actions {
                            position: absolute;
                            top: 34px;
                            right: 0;
                            bottom: 0;
                            left: 0;
                            display: flex;
                            justify-content: center;
                            align-items: center;
                            background-color: rgba(0, 0, 0, .5);
                            cursor: pointer;
                            transition: all .15s ease;

                            svg {
                                width: 16px;
                                height: auto;

                                path {
                                    fill: #fff;
                                }
                            }

                            @media (min-width: 762px) {
                                transition: all .15s ease;

                                &:hover {
                                    svg {
                                        width: 30px;
                                    }
                                }

                            }
                        }

                        @media (min-width: 762px) {
                            &:hover {
                                .user-avatar__actions {
                                    top: 0;
                                }
                            }
                        }
                    }
                }
            }
        }
    }
}
</style>