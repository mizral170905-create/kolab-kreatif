<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import { Head, Link, router, usePage } from '@inertiajs/vue3';
import { ArrowLeft, ImagePlus, Plus, Sparkles, Upload, X } from '@lucide/vue';
import PageBanner from '@/components/site/PageBanner.vue';

defineProps<{ categories: any[] }>();

const page = usePage<any>();
const errors = computed(() => page.props.errors || {});

const form = ref({
    title: '',
    description: '',
    category_id: '',
    required_skills: [] as string[],
    skillInput: '',
    team_size: 3,
    deadline: '',
    cover_image_url: '',
});

const coverFile = ref<File | null>(null);
const coverPreview = ref('');
const coverImageError = ref(false);

const setCoverPreview = (file: File | null) => {
    if (coverPreview.value.startsWith('blob:'))
        URL.revokeObjectURL(coverPreview.value);
    coverFile.value = file;
    coverPreview.value = file ? URL.createObjectURL(file) : '';
    coverImageError.value = false;
};

const onCoverFile = (event: Event) => {
    const input = event.target as HTMLInputElement;
    const file = input.files?.[0] ?? null;
    setCoverPreview(file);
};

const clearCoverFile = () => {
    setCoverPreview(null);
    const input = document.querySelector<HTMLInputElement>('#cover-file');
    if (input) input.value = '';
};

watch(
    () => form.value.cover_image_url,
    () => {
        coverImageError.value = false;
    },
);

const previewSrc = computed(
    () => coverPreview.value || form.value.cover_image_url.trim(),
);

const pinterestPageUrl = computed(() =>
    /pinterest\.com\/pin\/|pin\.it\//i.test(form.value.cover_image_url.trim()),
);

const addSkill = () => {
    const value = form.value.skillInput.trim();
    if (value && !form.value.required_skills.includes(value)) {
        form.value.required_skills.push(value);
    }
    form.value.skillInput = '';
};

const submit = () => {
    const data = new FormData();
    data.append('title', form.value.title);
    data.append('description', form.value.description);
    data.append('category_id', String(form.value.category_id));
    form.value.required_skills.forEach((skill, i) =>
        data.append(`required_skills[${i}]`, skill),
    );
    data.append('team_size', String(form.value.team_size));
    if (form.value.deadline) data.append('deadline', form.value.deadline);
    if (coverFile.value) data.append('cover_image', coverFile.value);
    else if (form.value.cover_image_url.trim())
        data.append('cover_image_url', form.value.cover_image_url.trim());

    router.post('/proyek', data, { forceFormData: true });
};
</script>

<template>
    <Head title="Buat Proyek" />

    <PageBanner
        eyebrow="Buat Proyek Baru"
        title="Wujudkan idemu, ajak kreator lain bergabung"
        description="Ceritakan proyekmu dengan jelas agar orang yang tepat tertarik untuk ikut berkolaborasi."
    />

    <div class="site-container max-w-4xl py-12">
        <Link
            href="/proyek"
            class="mb-6 inline-flex items-center gap-2 text-sm font-semibold text-slate-500 hover:text-brand-400"
        >
            <ArrowLeft class="size-4" /> Kembali ke proyek
        </Link>

        <form class="card-soft p-6 sm:p-8" @submit.prevent="submit">
            <div
                class="mb-8 flex items-center gap-3 border-b border-slate-200 pb-6"
            >
                <span
                    class="flex size-11 items-center justify-center rounded-xl bg-brand-500/10 text-brand-400"
                    ><Sparkles class="size-5"
                /></span>
                <div>
                    <h2 class="text-lg font-bold text-slate-900">
                        Detail Proyek
                    </h2>
                    <p class="text-xs text-slate-500">
                        Semua field bertanda * wajib diisi.
                    </p>
                </div>
            </div>

            <div class="grid gap-6 sm:grid-cols-2">
                <div class="sm:col-span-2">
                    <label class="field-label" for="title">Nama Proyek *</label>
                    <input
                        id="title"
                        v-model="form.title"
                        class="field-input"
                        placeholder="Contoh: Platform Kolaborasi Kreator Lokal"
                    />
                    <p v-if="errors.title" class="mt-1.5 text-xs text-red-600">
                        {{ errors.title }}
                    </p>
                </div>

                <div class="sm:col-span-2">
                    <label class="field-label" for="description"
                        >Deskripsi Proyek *</label
                    >
                    <textarea
                        id="description"
                        v-model="form.description"
                        rows="6"
                        class="field-input resize-y"
                        placeholder="Ceritakan tujuan proyek, lingkup pekerjaan, dan hasil yang ingin dicapai..."
                    ></textarea>
                    <p
                        v-if="errors.description"
                        class="mt-1.5 text-xs text-red-600"
                    >
                        {{ errors.description }}
                    </p>
                </div>

                <div>
                    <label class="field-label" for="category">Kategori *</label>
                    <select
                        id="category"
                        v-model="form.category_id"
                        class="field-input"
                    >
                        <option value="" disabled>Pilih kategori</option>
                        <option
                            v-for="category in categories"
                            :key="category.id"
                            :value="category.id"
                        >
                            {{ category.name }}
                        </option>
                    </select>
                    <p
                        v-if="errors.category_id"
                        class="mt-1.5 text-xs text-red-600"
                    >
                        {{ errors.category_id }}
                    </p>
                </div>

                <div>
                    <label class="field-label" for="team_size"
                        >Jumlah Anggota Tim *</label
                    >
                    <input
                        id="team_size"
                        v-model.number="form.team_size"
                        type="number"
                        min="1"
                        max="20"
                        class="field-input"
                    />
                    <p
                        v-if="errors.team_size"
                        class="mt-1.5 text-xs text-red-600"
                    >
                        {{ errors.team_size }}
                    </p>
                </div>

                <div class="sm:col-span-2">
                    <label class="field-label" for="skills"
                        >Keterampilan yang Dibutuhkan</label
                    >
                    <div class="flex gap-2">
                        <input
                            id="skills"
                            v-model="form.skillInput"
                            class="field-input"
                            placeholder="Contoh: UI Design"
                            @keydown.enter.prevent="addSkill"
                        />
                        <button
                            type="button"
                            class="btn-secondary shrink-0 !px-4"
                            @click="addSkill"
                        >
                            <Plus class="size-4" />
                        </button>
                    </div>
                    <div
                        v-if="form.required_skills.length"
                        class="mt-3 flex flex-wrap gap-2"
                    >
                        <span
                            v-for="skill in form.required_skills"
                            :key="skill"
                            class="chip"
                        >
                            {{ skill }}
                            <button
                                type="button"
                                class="ml-1 text-brand-400 hover:text-brand-400"
                                @click="
                                    form.required_skills =
                                        form.required_skills.filter(
                                            (s) => s !== skill,
                                        )
                                "
                            >
                                <X class="size-3" />
                            </button>
                        </span>
                    </div>
                    <p class="mt-2 text-xs text-slate-500">
                        Tekan Enter atau tombol + untuk menambahkan keahlian.
                    </p>
                </div>

                <div>
                    <label class="field-label" for="deadline"
                        >Batas Waktu Pengerjaan</label
                    >
                    <input
                        id="deadline"
                        v-model="form.deadline"
                        type="date"
                        class="field-input"
                    />
                    <p
                        v-if="errors.deadline"
                        class="mt-1.5 text-xs text-red-600"
                    >
                        {{ errors.deadline }}
                    </p>
                </div>

                <div class="sm:col-span-2">
                    <label class="field-label">Gambar Sampul</label>
                    <div class="grid gap-4 sm:grid-cols-2">
                        <label
                            for="cover-file"
                            class="flex cursor-pointer flex-col items-center justify-center rounded-2xl border-2 border-dashed border-brand-500/30 bg-brand-500/5 px-5 py-6 text-center transition hover:border-brand-400 hover:bg-brand-500/10"
                        >
                            <span
                                class="mb-2 flex size-10 items-center justify-center rounded-xl bg-white text-brand-400 shadow-sm"
                                ><Upload class="size-4"
                            /></span>
                            <p class="text-sm font-semibold text-slate-800">
                                Unggah dari folder
                            </p>
                            <p class="mt-1 text-xs text-slate-500">
                                PNG, JPG, atau WEBP, maks. 5 MB
                            </p>
                            <input
                                id="cover-file"
                                type="file"
                                accept="image/*"
                                class="hidden"
                                @change="onCoverFile"
                            />
                        </label>

                        <div class="flex flex-col justify-center">
                            <label class="field-label" for="cover-url"
                                >Atau URL gambar</label
                            >
                            <input
                                id="cover-url"
                                v-model="form.cover_image_url"
                                type="url"
                                class="field-input"
                                placeholder="https://contoh.com/gambar.jpg"
                            />
                            <p class="mt-2 text-xs text-slate-500">
                                Isi URL jika gambar sudah di-hosting online.
                            </p>
                            <p
                                v-if="pinterestPageUrl"
                                class="mt-2 text-xs text-amber-600"
                            >
                                Link halaman Pinterest bukan gambar. Klik kanan
                                gambar lalu pilih "Copy image address", atau unduh
                                lalu unggah dari folder.
                            </p>
                        </div>
                    </div>
                    <p
                        v-if="errors.cover_image || errors.cover_image_url"
                        class="mt-1.5 text-xs text-red-600"
                    >
                        {{ errors.cover_image || errors.cover_image_url }}
                    </p>
                    <div
                        v-if="coverFile"
                        class="mt-3 inline-flex items-center gap-2 rounded-lg bg-brand-500/10 px-3 py-1.5 text-xs font-semibold text-brand-500"
                    >
                        <ImagePlus class="size-3.5" />
                        <span class="max-w-[240px] truncate">{{
                            coverFile.name
                        }}</span>
                        <button
                            type="button"
                            class="text-brand-400 hover:text-red-500"
                            @click="clearCoverFile"
                        >
                            <X class="size-3.5" />
                        </button>
                    </div>
                </div>
            </div>

            <div
                v-if="previewSrc && !coverImageError"
                class="mt-6 overflow-hidden rounded-2xl border border-slate-200"
            >
                <img
                    :src="previewSrc"
                    alt="Pratinjau sampul"
                    class="h-48 w-full object-cover"
                    referrerpolicy="no-referrer"
                    @error="coverImageError = true"
                />
            </div>
            <div
                v-else-if="previewSrc && coverImageError"
                class="mt-6 flex items-center gap-3 rounded-2xl border border-amber-200 bg-amber-50 px-5 py-6 text-sm text-amber-700"
            >
                <ImagePlus class="size-5" /> URL gambar tidak dapat dimuat.
                Periksa kembali URL atau unggah file dari folder.
            </div>
            <div
                v-else
                class="mt-6 flex items-center gap-3 rounded-2xl border border-dashed border-slate-300 bg-slate-50 px-5 py-6 text-sm text-slate-500"
            >
                <ImagePlus class="size-5" /> Pratinjau gambar sampul akan tampil
                di sini.
            </div>

            <div
                class="mt-8 flex flex-wrap gap-3 border-t border-slate-200 pt-6"
            >
                <button type="submit" class="btn-primary">
                    Publikasikan Proyek <Sparkles class="size-4" />
                </button>
                <Link href="/proyek" class="btn-secondary">Batal</Link>
            </div>
        </form>
    </div>
</template>
