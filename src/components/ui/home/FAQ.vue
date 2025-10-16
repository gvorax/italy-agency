<script lang="ts" setup>
import { computed } from 'vue'
import { useI18n } from 'vue-i18n'
import EAccordion, { type IAccordionItem } from '@/components/ui/accordion/EAccordion.vue'

const { t, locale } = useI18n()

const items = computed<IAccordionItem[]>(() => {
  if (locale.value === 'uz') {
    return [
      { title: 'Qabul uchun qanday hujjatlar kerak?', text: 'CV, motivatsiya xati, akademik transcript, IELTS, xorijiy pasport va boshqalar.' },
      { title: 'Qabul uchun IELTS kerakmi?', text: '99% holatlarda universitetlar til sertifikatini talab qiladi. Ba\'zi universitetlar agar oldingi ta\'lim to\'liq ingliz tilida bo\'lgan bo\'lsa va buni rasman tasdiqlash mumkin bo\'lsa, sertifikatsiz qabul qiladi.' },
      { title: 'Qabul uchun qanday IELTS balli kerak?', text: 'Kerakli ball yo\'nalish va universitetga bog\'liq. Ko\'pgina dasturlarda IELTS 5.5 yetarli, ammo English Studies bilan bog\'liq mutaxassisliklar uchun kamida 7.0 kerak.' },
      { title: 'Foundation nima?', text: 'Italiyada bakalavriatga qabul uchun 12 yillik ta\'lim talab qilinadi. O\'zbekistonda maktab 11 yil davom etganligi sababli, abituriyentlar Foundation - tayyorlov kursidan o\'tishlari kerak. Undan keyin Italiyada bakalavriatda o\'qish 3 yil davom etadi.' },
      { title: 'Foundation uchun til sertifikati kerakmi?', text: 'Ha' },
      { title: 'Bakalavriatga qabul uchun SAT majburiymi?', text: 'Ha, ko\'p hollarda - taxminan 90% italyan universitetlari SAT yoki TOLC (kirish testi) mavjudligini talab qiladi.' },
      { title: 'TOLC nima?', text: 'TOLC (Test OnLine CISIA) - bu italyan universitetlari tomonidan bakalavriatga qabul uchun o\'tkaziladigan onlayn kirish imtihoni.' },
      { title: '4-kursda o\'qiyapman, diplom yo\'q. Magistraturaga topshira olamanmi?', text: 'Ha, mumkin. Diplom o\'rniga topshirishda 6-7 semestr uchun baholar bilan Academic Transcript taqdim etish kerak.' },
      { title: 'Boshqa mutaxassislikka topshirish mumkinmi?', text: 'Yo\'q, 99% hollarda oldingi ta\'limingizdan juda farq qiladigan yo\'nalishga topshirsangiz, rad etilasiz.' },
      { title: 'Application Fee nima?', text: 'Bu hujjat topshirishda universitet tomonidan olinadigan ro\'yxatga olish to\'lovi. O\'rtacha 20-60 evro.' }
    ]
  } else if (locale.value === 'ru') {
    return [
      { title: 'Какие документы нужны для поступления?', text: 'CV, motivation letter, academic transcript, IELTS, загран паспорт и другие.' },
      { title: 'Нужен ли IELTS для поступления?', text: 'В 99% случаев университеты требуют языковой сертификат. Некоторые вузы принимают без сертификата, если предыдущее образование было полностью на английском языке.' },
      { title: 'Какой балл IELTS нужен для поступления?', text: 'Требуемый балл зависит от направления и университета. Во многих программах достаточно IELTS 5.5, однако для специальностей, связанных с English Studies требуется минимум 7.0.' },
      { title: 'Что такое Foundation?', text: 'В Италии для поступления на бакалавриат требуется 12-летнее образование. Так как в Узбекистане школа длится 11 лет, абитуриентам необходимо пройти Foundation — подготовительный курс. После него обучение в Италии на бакалавриате занимает 3 года.' },
      { title: 'Требуется ли языковой сертификат для Foundation?', text: 'Да' },
      { title: 'Для поступления на бакалавриат обязательно ли иметь SAT?', text: 'Да, в большинстве случаев — около 90% итальянских университетов требуют наличие SAT или TOLC (вступительный тест).' },
      { title: 'Что такое TOLC?', text: 'TOLC (Test OnLine CISIA) — это онлайн-вступительный экзамен, который проводится итальянскими университетами для поступления на бакалавриат.' },
      { title: 'Учусь на 4 курсе, у меня нет диплома. Могу ли подать на магистратуру?', text: 'Да, можно. Вместо диплома при подаче нужно предоставить Academic Transcript — выписку с оценками за 6–7 семестров.' },
      { title: 'Можно ли подать на другую специальность?', text: 'Нет, в 99% случаев при подаче на направление, сильно отличающееся от вашего предыдущего образования, вы получите отказ.' },
      { title: 'Что такое Application Fee?', text: 'Это регистрационный взнос, который взимает университет при подаче документов. Размер взноса в среднем составляет от 20 до 60 евро.' }
    ]
  } else {
    return [
      { title: 'What documents are needed for admission?', text: 'CV, motivation letter, academic transcript, IELTS, foreign passport and others.' },
      { title: 'Is IELTS required for admission?', text: 'In 99% of cases, universities require a language certificate. Some universities accept without a certificate if previous education was entirely in English.' },
      { title: 'What IELTS score is needed for admission?', text: 'The required score depends on the program and university. In many programs, IELTS 5.5 is sufficient, however for English Studies specializations, a minimum of 7.0 is required.' },
      { title: 'What is Foundation?', text: 'In Italy, 12 years of education is required for bachelor\'s admission. Since school in Uzbekistan lasts 11 years, applicants need to complete Foundation - a preparatory course. After it, bachelor\'s studies in Italy take 3 years.' },
      { title: 'Is a language certificate required for Foundation?', text: 'Yes' },
      { title: 'Is SAT mandatory for bachelor\'s admission?', text: 'Yes, in most cases - about 90% of Italian universities require SAT or TOLC (entrance test).' },
      { title: 'What is TOLC?', text: 'TOLC (Test OnLine CISIA) is an online entrance exam conducted by Italian universities for bachelor\'s admission.' },
      { title: 'I\'m a 4th year student, I don\'t have a diploma. Can I apply for master\'s?', text: 'Yes, you can. Instead of a diploma, you need to provide an Academic Transcript - a statement with grades for 6-7 semesters.' },
      { title: 'Can I apply for a different specialty?', text: 'No, in 99% of cases, if you apply for a program that differs significantly from your previous education, you will be rejected.' },
      { title: 'What is Application Fee?', text: 'It is a registration fee charged by the university when submitting documents. The fee averages from 20 to 60 euros.' }
    ]
  }
})
</script>

<template>
  <div class="px-4 relative">
    <div class="max-w-4xl mx-auto">
      <EAccordion :items="items" class="animate-fade-in-up" style="animation-delay: 0.2s;" />
    </div>
  </div>
</template>
