import React from 'react';
import { useLanguage } from '../context/LanguageContext';
import { LANGUAGES, LanguageCode } from '../i18n/translations';

// Small, unobtrusive language dropdown — deliberately styled to match the
// existing text-based controls in the top bar rather than introducing a new look.
const LanguageSelector: React.FC<{ className?: string }> = ({ className }) => {
  const { language, setLanguage, t } = useLanguage();

  return (
    <select
      aria-label={t('common.language')}
      value={language}
      onChange={(e) => setLanguage(e.target.value as LanguageCode)}
      className={`text-xs border border-gray-300 bg-white text-charcoal px-2 py-1 font-bold uppercase focus:outline-none focus:border-primary ${className || ''}`}
    >
      {LANGUAGES.map((l) => (
        <option key={l.code} value={l.code}>{l.native}</option>
      ))}
    </select>
  );
};

export default LanguageSelector;
