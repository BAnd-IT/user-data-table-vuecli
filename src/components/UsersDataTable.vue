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

        <div v-if="loading" class="datatable-info">Загрузка данных...</div>
        <div v-else-if="filteredAndSortedUsers.length === 0" class="datatable-info">Нет данных, соответствующих
            параметрам фильтрации</div>

        <div v-else class="datatable-users">
            <table class="users-table">
                <thead class="users-table__header">
                    <tr class="users-table__header-row">
                        <th class="users-table__header-cell users-table__header-cell--unsortable">Фото</th>
                        <th class="users-table__header-cell" @click="sortBy('firstName')">
                            <div class="sortable-header">
                                <span>Имя</span>
                                <div class="sort-indicator">
                                    <svg v-if="sortColumn === 'firstName' && sortDirection === 'asc'"
                                        xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                                        <title>sort-ascending</title>
                                        <path
                                            d="M19 17H22L18 21L14 17H17V3H19M2 17H12V19H2M6 5V7H2V5M2 11H9V13H2V11Z" />
                                    </svg>
                                    <svg v-else-if="sortColumn === 'firstName' && sortDirection === 'desc'"
                                        xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                                        <title>sort-descending</title>
                                        <path d="M19 7H22L18 3L14 7H17V21H19M2 17H12V19H2M6 5V7H2V5M2 11H9V13H2V11Z" />
                                    </svg>
                                    <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#bebebe">
                                        <title>sort</title>
                                        <path
                                            d="M18 21L14 17H17V7H14L18 3L22 7H19V17H22M2 19V17H12V19M2 13V11H9V13M2 7V5H6V7H2Z" />
                                    </svg>
                                </div>
                            </div>
                        </th>
                        <th class="users-table__header-cell" @click="sortBy('lastName')">
                            <div class="sortable-header">
                                <span>Фамилия</span>
                                <div class="sort-indicator">
                                    <svg v-if="sortColumn === 'lastName' && sortDirection === 'asc'"
                                        xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                                        <title>sort-ascending</title>
                                        <path
                                            d="M19 17H22L18 21L14 17H17V3H19M2 17H12V19H2M6 5V7H2V5M2 11H9V13H2V11Z" />
                                    </svg>
                                    <svg v-else-if="sortColumn === 'lastName' && sortDirection === 'desc'"
                                        xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                                        <title>sort-descending</title>
                                        <path d="M19 7H22L18 3L14 7H17V21H19M2 17H12V19H2M6 5V7H2V5M2 11H9V13H2V11Z" />
                                    </svg>
                                    <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#bebebe">
                                        <title>sort</title>
                                        <path
                                            d="M18 21L14 17H17V7H14L18 3L22 7H19V17H22M2 19V17H12V19M2 13V11H9V13M2 7V5H6V7H2Z" />
                                    </svg>
                                </div>
                            </div>
                        </th>
                        <th class="users-table__header-cell" @click="sortBy('age')">
                            <div class="sortable-header">
                                <span>Возраст</span>
                                <div class="sort-indicator">
                                    <svg v-if="sortColumn === 'age' && sortDirection === 'asc'"
                                        xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                                        <title>sort-ascending</title>
                                        <path
                                            d="M19 17H22L18 21L14 17H17V3H19M2 17H12V19H2M6 5V7H2V5M2 11H9V13H2V11Z" />
                                    </svg>
                                    <svg v-else-if="sortColumn === 'age' && sortDirection === 'desc'"
                                        xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24">
                                        <title>sort-descending</title>
                                        <path d="M19 7H22L18 3L14 7H17V21H19M2 17H12V19H2M6 5V7H2V5M2 11H9V13H2V11Z" />
                                    </svg>
                                    <svg v-else xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="#bebebe">
                                        <title>sort</title>
                                        <path
                                            d="M18 21L14 17H17V7H14L18 3L22 7H19V17H22M2 19V17H12V19M2 13V11H9V13M2 7V5H6V7H2Z" />
                                    </svg>
                                </div>
                            </div>
                        </th>
                        <th class="users-table__header-cell">email</th>
                    </tr>
                </thead>
                <tbody class="users-table__content">
                    <tr v-for="(user, index) in filteredAndSortedUsers" :key="index" class="users-table__row">
                        <td class="users-table__cell users-table__cell--avatar">
                            <div class="user-avatar"
                                :style="{ 'backgroundColor': getAvatarColor(user.firstName, user.lastName) }">
                                <img v-if="user.photo" :src="user.photo"
                                    :alt="getInitials(user.firstName, user.lastName)"
                                    @error="handleImageError(user.id)" />
                                <div v-else class="user-avatar__initials">
                                    <div>{{ getInitials(user.firstName, user.lastName) }}</div>
                                </div>

                                <div class="user-avatar__actions" @click="openPhotoDialog(user.id)">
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

        <!-- Диалог загрузки фото -->
        <div v-if="isPhotoDialogOpen" class="modal-overlay">
            <div class="modal">
                <div class="modal__header">
                    <h3 class="modal__title">
                        {{ selectedUser ? `Фото пользователя ${selectedUser.firstName} ${selectedUser.lastName}` :
                            'Загрузка фото' }}
                    </h3>
                    <button @click="closeDialog" class="modal__close">&times;</button>
                </div>
                <div class="modal__content">
                    <!-- Переключение между методами -->
                    <div class="upload-methods">
                        <div class="upload-methods__tabs">
                            <button @click="activeMethod = 'file'"
                                :class="['upload-methods__tab', { 'upload-methods__tab--active': activeMethod === 'file' }]">
                                Загрузить файл
                            </button>
                            <button @click="activeMethod = 'url'"
                                :class="['upload-methods__tab', { 'upload-methods__tab--active': activeMethod === 'url' }]">
                                Ввести URL
                            </button>
                        </div>

                        <!-- Контент для загрузки файла -->
                        <div v-if="activeMethod === 'file'" class="upload-methods__content">
                            <div class="file-upload" @dragover.prevent="dragover = true" @dragleave="dragover = false"
                                @drop="handleDrop" :class="{ 'file-upload--dragover': dragover }">
                                <input type="file" ref="fileInput" accept="image/*" @change="handleFileSelect"
                                    class="file-upload__input">
                                <p class="file-upload__text">
                                    Перетащите файл сюда или
                                    <button @click="triggerFileInput" class="file-upload__browse">выберите файл</button>
                                </p>
                                <p class="file-upload__hint">Поддерживаемые форматы: JPG, PNG, GIF, WebP. Максимальный
                                    размер: 1MB</p>

                                <div v-if="selectedFile" class="file-upload__selected">
                                    <div class="file-upload__info">
                                        <span class="file-upload__name">{{ selectedFile.name }}</span>
                                        <span class="file-upload__size">{{ formatFileSize(selectedFile.size) }}</span>
                                    </div>
                                    <button @click="clearFile" class="file-upload__clear">×</button>
                                </div>
                            </div>
                        </div>

                        <!-- Контент для ввода URL -->
                        <div v-else class="upload-methods__content">
                            <div class="url-input">
                                <input type="url" v-model="photoUrl" placeholder="https://example.com/photo.jpg"
                                    class="url-input__field" @input="validateUrl">
                                <div v-if="urlError" class="url-input__error">{{ urlError }}</div>

                                <div class="url-input__preview" v-if="photoUrl && !urlError">
                                    <p class="url-input__preview-title">Предпросмотр:</p>
                                    <div class="url-input__preview-container">
                                        <img :src="photoUrl" @load="previewLoaded = true" @error="handlePreviewError"
                                            class="url-input__preview-image"
                                            :class="{ 'url-input__preview-image--loaded': previewLoaded }" />
                                        <div v-if="!previewLoaded && !previewError" class="url-input__preview-loading">
                                            <div class="url-input__spinner"></div>
                                        </div>
                                        <div v-if="previewError" class="url-input__preview-error">
                                            Не удалось загрузить изображение по указанному URL
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Предпросмотр текущего фото -->
                    <div v-if="selectedUser?.photo" class="current-photo">
                        <p class="current-photo__title">Текущее фото:</p>
                        <div class="current-photo__container">
                            <img :src="selectedUser.photo" alt="Текущее фото" class="current-photo__image" />
                        </div>
                    </div>
                </div>
                <div class="modal__footer">
                    <button @click="closeDialog" class="button button--secondary">Отмена</button>
                    <button @click="savePhoto" class="button button--primary" :disabled="!canSave">
                        {{ selectedFile || photoUrl ? 'Сохранить фото' : 'Закрыть' }}
                    </button>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue';
import { usersMockData } from '@/data/usersMockData.js';

const users = ref([]);
const loading = ref(true);
const ageFilter = ref(18);
const imageLoading = ref({});

// Сортировка
const sortColumn = ref(null);
const sortDirection = ref('asc'); // 'asc', 'desc', или null для сброса

// Диалог
const isPhotoDialogOpen = ref(false);
const selectedUserId = ref(null);
const activeMethod = ref('file'); // 'file' или 'url'

// Данные для загрузки файла
const dragover = ref(false);
const selectedFile = ref(null);
const fileInput = ref(null);

// Данные для URL
const photoUrl = ref('');
const urlError = ref('');
const previewError = ref(false);
const previewLoaded = ref(false);

// Вычисляемые свойства
const selectedUser = computed(() => {
    return users.value.find(user => user.id === selectedUserId.value);
});

const canSave = computed(() => {
    if (activeMethod.value === 'file') {
        return !!selectedFile.value;
    } else {
        return !!photoUrl.value && !urlError.value && !previewError.value;
    }
});

const filteredUsers = computed(() => {
    return [...users.value].filter(user => user.age >= ageFilter.value);
});

const filteredAndSortedUsers = computed(() => {
    let result = [...filteredUsers.value];

    if (sortColumn.value && sortDirection.value) {
        result.sort((a, b) => {
            const aValue = a[sortColumn.value];
            const bValue = b[sortColumn.value];

            if (sortColumn.value === 'age') {
                // Для числового поля возраст
                return sortDirection.value === 'asc'
                    ? aValue - bValue
                    : bValue - aValue;
            } else {
                // Для строковых полей
                if (aValue < bValue) return sortDirection.value === 'asc' ? -1 : 1;
                if (aValue > bValue) return sortDirection.value === 'asc' ? 1 : -1;
                return 0;
            }
        });
    }

    return result;
});

// Вспомогательные функции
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

const formatFileSize = (bytes) => {
    if (bytes === 0) return '0 Bytes';
    const k = 1024;
    const sizes = ['Bytes', 'KB', 'MB', 'GB'];
    const i = Math.floor(Math.log(bytes) / Math.log(k));
    return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
};

// Функция сортировки
const sortBy = (column) => {
    if (sortColumn.value === column) {
        // Переключаем направление
        if (sortDirection.value === 'asc') {
            sortDirection.value = 'desc';
        } else if (sortDirection.value === 'desc') {
            // Сбрасываем сортировку
            sortColumn.value = null;
            sortDirection.value = 'asc';
        }
    } else {
        // Устанавливаем новую колонку
        sortColumn.value = column;
        sortDirection.value = 'asc';
    }
};

// Диалоговые функции
const openPhotoDialog = (userId) => {
    selectedUserId.value = userId;
    isPhotoDialogOpen.value = true;
    activeMethod.value = 'file';
    resetForm();
};

const closeDialog = () => {
    isPhotoDialogOpen.value = false;
    selectedUserId.value = null;
    resetForm();
};

const resetForm = () => {
    selectedFile.value = null;
    photoUrl.value = '';
    urlError.value = '';
    previewError.value = false;
    previewLoaded.value = false;
    dragover.value = false;

    if (fileInput.value) {
        fileInput.value.value = '';
    }
};

// Обработка файлов
const triggerFileInput = () => {
    if (fileInput.value) {
        fileInput.value.click();
    }
};

const handleFileSelect = (event) => {
    const file = event.target.files[0];
    if (!file) return;
    validateAndSetFile(file);
};

const handleDrop = (event) => {
    event.preventDefault();
    dragover.value = false;

    const files = event.dataTransfer.files;
    if (files.length > 0) {
        const file = files[0];
        validateAndSetFile(file);
    }
};

const validateAndSetFile = (file) => {
    // Проверяем, что файл является изображением
    if (!file.type.startsWith('image/')) {
        alert('Пожалуйста, выберите файл изображения');
        return;
    }

    // Проверяем размер файла
    const maxSize = 1 * 1024 * 1024;
    if (file.size > maxSize) {
        alert('Размер файла не должен превышать 1MB');
        return;
    }

    selectedFile.value = file;
};

const clearFile = () => {
    selectedFile.value = null;
    if (fileInput.value) {
        fileInput.value.value = '';
    }
};

// Обработка URL
const validateUrl = () => {
    if (!photoUrl.value) {
        urlError.value = '';
        previewError.value = false;
        previewLoaded.value = false;
        return;
    }

    // Проверяем формат URL
    try {
        const urlObj = new URL(photoUrl.value);
        // Проверяем, что это HTTP/HTTPS URL
        if (!['http:', 'https:'].includes(urlObj.protocol)) {
            urlError.value = 'Используйте HTTP или HTTPS URL';
            return;
        }

        urlError.value = '';
        previewError.value = false;
        previewLoaded.value = false;
    } catch {
        urlError.value = 'Пожалуйста, введите корректный URL';
    }
};

const handlePreviewError = () => {
    previewError.value = true;
    previewLoaded.value = false;
};

watch(() => photoUrl.value, () => {
    validateUrl();
});

// Сохранение фото
const savePhoto = async () => {
    if (!selectedUserId.value) return;

    if (activeMethod.value === 'file' && selectedFile.value) {
        await saveFilePhoto();
    } else if (activeMethod.value === 'url' && photoUrl.value && !urlError.value) {
        await saveUrlPhoto();
    } else {
        closeDialog();
    }
};

const saveFilePhoto = () => {
    const reader = new FileReader();

    reader.onloadstart = () => {
        imageLoading.value[selectedUserId.value] = true;
    };

    reader.onload = (e) => {
        updateUserPhoto(selectedUserId.value, e.target.result);
        imageLoading.value[selectedUserId.value] = false;
        closeDialog();
    };

    reader.onerror = () => {
        alert('Ошибка при чтении файла');
        imageLoading.value[selectedUserId.value] = false;
    };

    reader.readAsDataURL(selectedFile.value);
};

const saveUrlPhoto = async () => {
    if (!selectedUserId.value || !photoUrl.value) return;

    updateUserPhoto(selectedUserId.value, photoUrl.value);

    closeDialog();
};

const handleImageError = (userId) => {
    updateUserPhoto(userId, null);
    imageLoading.value[userId] = false;
};

// Общая функция для обновления фото пользователя
const updateUserPhoto = (userId, photoData) => {
    const userIndex = users.value.findIndex(user => user.id === userId);
    if (userIndex !== -1) {
        users.value[userIndex] = {
            ...users.value[userIndex],
            photo: photoData
        };

        saveUserPhoto(userId, photoData);
    } else {
        console.error('Пользователь не найден:', userId);
    }
};

// Функция для сохранения фото пользователя
const saveUserPhoto = (userId, photoData) => {
    try {
        const savedPhotos = JSON.parse(localStorage.getItem('userPhotos')) || {};
        if (photoData) {
            savedPhotos[userId] = photoData;
        } else {
            delete savedPhotos[userId];
        }
        localStorage.setItem('userPhotos', JSON.stringify(savedPhotos));
    } catch (error) {
        console.error('Ошибка при сохранении фото:', error);
    }
};

// Функция для загрузки сохраненных фото
const loadSavedPhotos = () => {
    try {
        const savedPhotos = JSON.parse(localStorage.getItem('userPhotos')) || {};
        users.value = users.value.map(user => ({
            ...user,
            photo: savedPhotos[user.id] || user.photo
        }));
    } catch (error) {
        console.error('Ошибка при загрузке сохраненных фото:', error);
    }
};

onMounted(() => {
    users.value = usersMockData;
    loadSavedPhotos();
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

    &-info {
        padding: 16px;
        background-color: #f1f1f1;
        text-align: center;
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
                    cursor: pointer;
                    user-select: none;
                    transition: background-color 0.2s;

                    &:not(&--unsortable):hover {
                        background-color: #f5f5f5;
                        cursor: default;
                    }

                    // Стили для сортировки
                    .sortable-header {
                        display: flex;
                        align-items: center;
                        justify-content: space-between;
                        gap: 8px;
                    }

                    .sort-indicator {
                        display: flex;
                        align-items: center;
                        justify-content: center;
                        width: 16px;
                        height: 16px;
                    }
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

// Модальное окно
.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, .5);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 1000;
}

.modal {
    background: #fff;
    border-radius: 8px;
    width: 90%;
    max-width: 600px;
    max-height: 90vh;
    display: flex;
    flex-direction: column;

    &__header {
        padding: 20px;
        border-bottom: 1px solid rgba(0, 0, 0, 0.12);
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    &__title {
        margin: 0;
        font-size: 18px;
    }

    &__close {
        background: none;
        border: none;
        font-size: 24px;
        cursor: pointer;
        padding: 0;
        width: 30px;
        height: 30px;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 50%;
        transition: background-color 0.2s;

        &:hover {
            background-color: #f5f5f5;
        }
    }

    &__content {
        padding: 20px;
        flex: 1;
        overflow-y: auto;
    }

    &__footer {
        padding: 20px;
        border-top: 1px solid rgba(0, 0, 0, 0.12);
        display: flex;
        justify-content: flex-end;
        gap: 12px;
    }
}

.upload-methods {
    margin-bottom: 20px;

    &__tabs {
        display: flex;
        border-bottom: 1px solid rgba(0, 0, 0, 0.12);
        margin-bottom: 20px;
    }

    &__tab {
        padding: 12px 20px;
        background: none;
        border: none;
        border-bottom: 2px solid transparent;
        cursor: pointer;
        font-size: 14px;
        transition: all 0.2s;

        &:hover {
            color: #2196f3;
        }

        &--active {
            color: #2196f3;
            border-bottom-color: #2196f3;
            font-weight: 500;
        }
    }

    &__content {
        min-height: 100px;
    }
}

.file-upload {
    border: 2px dashed rgba(0, 0, 0, 0.12);
    border-radius: 8px;
    padding: 40px 20px;
    text-align: center;
    transition: all 0.3s;

    &--dragover {
        border-color: #2196f3;
        background-color: rgba(33, 150, 243, 0.05);
    }

    &__input {
        display: none;
    }

    &__text {
        margin: 0 0 8px 0;
        color: #616161;
    }

    &__browse {
        background: none;
        border: none;
        color: #2196f3;
        cursor: pointer;
        font-weight: 500;
        padding: 0;
        transition: text-decoration 0.2s;

        &:hover {
            text-decoration: underline;
        }
    }

    &__hint {
        margin: 0;
        font-size: 12px;
        color: #999;
    }

    &__selected {
        margin-top: 20px;
        padding: 12px;
        background: #fafafa;
        border-radius: 4px;
        display: flex;
        justify-content: space-between;
        align-items: center;
    }

    &__info {
        display: flex;
        flex-direction: column;
        gap: 4px;
    }

    &__name {
        font-weight: 500;
    }

    &__size {
        font-size: 12px;
        color: #999;
    }

    &__clear {
        background: none;
        border: none;
        font-size: 20px;
        cursor: pointer;
        width: 24px;
        height: 24px;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 50%;
        transition: background-color 0.2s;

        &:hover {
            background-color: rgba(0, 0, 0, 0.12);
        }
    }
}

.url-input {
    &__field {
        width: 100%;
        padding: 12px;
        border: 1px solid rgba(0, 0, 0, 0.12);
        border-radius: 4px;
        font-size: 14px;
        margin-bottom: 12px;
        transition: border-color 0.2s;

        &:focus {
            outline: none;
            border-color: #2196f3;
        }
    }

    &__error {
        color: #f44336;
        font-size: 12px;
        margin-top: 4px;
    }

    &__preview {
        margin-top: 20px;

        &-title {
            margin: 0 0 8px 0;
            font-size: 14px;
        }

        &-container {
            position: relative;
            min-height: 150px;
            border: 1px solid rgba(0, 0, 0, 0.12);
            border-radius: 4px;
            overflow: hidden;
        }

        &-image {
            width: 100%;
            height: auto;
            max-height: 200px;
            object-fit: contain;
            opacity: 0;
            transition: opacity 0.3s;

            &--loaded {
                opacity: 1;
            }
        }

        &-loading {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        &-error {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #f44336;
            font-size: 14px;
            background: rgba(255, 255, 255, 0.9);
            padding: 20px;
            text-align: center;
        }
    }

    &__spinner {
        width: 30px;
        height: 30px;
        border: 3px solid #f1f1f1;
        border-top-color: #2196f3;
        border-radius: 50%;
        animation: spin 0.8s linear infinite;
    }
}

.current-photo {
    margin-top: 20px;
    padding-top: 20px;
    border-top: 1px solid rgba(0, 0, 0, 0.12);

    &__title {
        margin: 0 0 12px 0;
        font-size: 14px;
        color: #666;
    }

    &__container {
        display: flex;
        justify-content: center;
    }

    &__image {
        width: 100px;
        height: 100px;
        object-fit: cover;
        border-radius: 50%;
        border: 2px solid rgba(0, 0, 0, 0.12);
    }
}

.button {
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    font-weight: 500;
    transition: background-color 0.2s;
    min-width: 80px;

    &--secondary {
        background-color: #f1f1f1;

        &:hover {
            background-color: #e0e0e0;
        }
    }

    &--primary {
        background-color: #2196f3;
        color: #fff;

        &:hover {
            background-color: #1976d2;
        }

        &:disabled {
            background-color: #999;
            cursor: not-allowed;
            opacity: 0.6;
        }
    }
}

@keyframes spin {
    to {
        transform: rotate(360deg);
    }
}
</style>