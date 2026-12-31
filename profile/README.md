## Hi there 👋Hlyther
import React, { useState } from 'react';
import { StepInfo } from '../types';
import { CheckCircle2, Circle, ArrowRight, ArrowLeft, Play, Sparkles } from 'lucide-react';

interface TutorialViewerProps {
  steps: StepInfo[];
  currentStepId: number;
  setCurrentStepId: (id: number) => void;
  lang: 'en' | 'ar';
  onGoToSimulator: () => void;
}

export const TutorialViewer: React.FC<TutorialViewerProps> = ({
  steps,
  currentStepId,
  setCurrentStepId,
  lang,
  onGoToSimulator,
}) => {
  const activeStep = steps.find((s) => s.id === currentStepId) || steps[0];

  return (
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <div className="grid grid-cols-1 lg:grid-cols-4 gap-8">
        {/* Sidebar Steps List */}
        <div className="lg:col-span-1 space-y-3">
          <div className="bg-slate-900 border border-slate-800 rounded-xl p-4 shadow-lg">
            <h3 className="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-3 px-2">
              {lang === 'ar' ? 'خطوات الدورة' : 'Course Steps'}
            </h3>
            <div className="space-y-1">
              {steps.map((step) => {
                const isActive = step.id === currentStepId;
                return (
                  <button
                    key={step.id}
                    onClick={() => setCurrentStepId(step.id)}
                    className={`w-full text-left rtl:text-right px-3 py-2.5 rounded-lg text-sm font-medium transition-all flex items-center space-x-3 rtl:space-x-reverse ${
                      isActive
                        ? 'bg-indigo-600 text-white shadow-md shadow-indigo-600/30'
                        : step.completed
                        ? 'bg-slate-800/80 text-emerald-400 hover:bg-slate-800'
                        : 'text-slate-300 hover:bg-slate-800/60'
                    }`}
                  >
                    {step.completed ? (
                      <CheckCircle2 className={`w-4 h-4 shrink-0 ${isActive ? 'text-white' : 'text-emerald-400'}`} />
                    ) : (
                      <Circle className={`w-4 h-4 shrink-0 ${isActive ? 'text-indigo-200' : 'text-slate-500'}`} />
                    )}
                    <span className="truncate">{step.title}</span>
                  </button>
                );
              })}
            </div>
          </div>

          <div className="bg-gradient-to-br from-indigo-900/40 to-purple-900/40 border border-indigo-500/20 rounded-xl p-4 text-center space-y-3">
            <Sparkles className="w-8 h-8 text-indigo-400 mx-auto" />
            <h4 className="font-semibold text-slate-200 text-sm">
              {lang === 'ar' ? 'جاهز للتطبيق العملي؟' : 'Ready to Practice?'}
            </h4>
            <p className="text-xs text-slate-400">
              {lang === 'ar'
                ? 'استخدم المحاكي التفاعلي لتطبيق كل ما تعلمته خطوة بخطوة.'
                : 'Test your knowledge in our interactive GitHub repository simulator.'}
            </p>
            <button
              onClick={onGoToSimulator}
              className="w-full py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold rounded-lg shadow transition-all flex items-center justify-center space-x-2 rtl:space-x-reverse"
            >
              <Play className="w-4 h-4 fill-current" />
              <span>{lang === 'ar' ? 'افتح المحاكي الآن' : 'Launch Simulator'}</span>
            </button>
          </div>
        </div>

        {/* Main Step Content */}
        <div className="lg:col-span-3">
          <div className="bg-slate-900 border border-slate-800 rounded-xl p-6 sm:p-8 shadow-xl space-y-6">
            <div className="flex items-center justify-between border-b border-slate-800 pb-4">
              <div className="flex items-center space-x-3 rtl:space-x-reverse">
                <span className="px-3 py-1 bg-indigo-500/20 text-indigo-400 text-xs font-semibold rounded-full border border-indigo-500/30">
                  Step {activeStep.id} of {steps.length}
                </span>
                <h2 className="text-xl sm:text-2xl font-bold text-slate-100">
                  {activeStep.title}
                </h2>
              </div>
              {activeStep.completed && (
                <span className="flex items-center space-x-1.5 rtl:space-x-reverse text-emerald-400 text-xs font-medium bg-emerald-500/10 px-3 py-1 rounded-full border border-emerald-500/20">
                  <CheckCircle2 className="w-4 h-4" />
                  <span>{lang === 'ar' ? 'مكتمل' : 'Completed'}</span>
                </span>
              )}
            </div>

            {/* Markdown rendered content approximation */}
            <div className="prose prose-invert max-w-none text-slate-300 space-y-4 leading-relaxed">
              {activeStep.content.split('\n\n').map((paragraph, idx) => {
                if (paragraph.startsWith('##')) {
                  return <h3 key={idx} className="text-lg font-bold text-indigo-300 mt-4">{paragraph.replace('##', '')}</h3>;
                }
                if (paragraph.startsWith('###')) {
                  return <h4 key={idx} className="font-semibold text-slate-200 mt-3">{paragraph.replace('###', '')}</h4>;
                }
                if (paragraph.startsWith('- ')) {
                  return (
                    <ul key={idx} className="list-disc pl-5 space-y-1">
                      {paragraph.split('\n').map((item, i) => (
                        <li key={i} className="text-sm text-slate-300">{item.replace('- ', '')}</li>
                      ))}
                    </ul>
                  );
                }
                if (paragraph.includes('1. ')) {
                  return (
                    <ol key={idx} className="list-decimal pl-5 space-y-2 text-sm text-slate-300">
                      {paragraph.split('\n').map((item, i) => (
                        <li key={i}>{item.replace(/^\d+\.\s/, '')}</li>
                      ))}
                    </ol>
                  );
                }
                return <p key={idx} className="text-sm sm:text-base">{paragraph}</p>;
              })}
            </div>

            {/* Bottom Pagination */}
            <div className="flex items-center justify-between pt-6 border-t border-slate-800">
              <button
                disabled={currentStepId === 1}
                onClick={() => setCurrentStepId(currentStepId - 1)}
                className={`flex items-center space-x-2 rtl:space-x-reverse px-4 py-2 rounded-lg text-sm font-medium transition-all ${
                  currentStepId === 1
                    ? 'bg-slate-800/40 text-slate-600 cursor-not-allowed'
                    : 'bg-slate-800 text-slate-200 hover:bg-slate-700'
                }`}
              >
                <ArrowLeft className="w-4 h-4 rtl:rotate-180" />
                <span>{lang === 'ar' ? 'السابق' : 'Previous Step'}</span>
              </button>

              <button
                onClick={() => {
                  if (currentStepId < steps.length) {
                    setCurrentStepId(currentStepId + 1);
                  } else {
                    onGoToSimulator();
                  }
                }}
                className="flex items-center space-x-2 rtl:space-x-reverse px-5 py-2 rounded-lg text-sm font-semibold bg-indigo-600 hover:bg-indigo-500 text-white shadow transition-all"
              >
                <span>{currentStepId === steps.length ? (lang === 'ar' ? 'ابدأ المحاكي' : 'Start Simulator') : (lang === 'ar' ? 'التالي' : 'Next Step')}</span>
                <ArrowRight className="w-4 h-4 rtl:rotate-180" />
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};{
  "name": "skillbridge-github-learning",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite --host 0.0.0.0 --port 3000",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@types/canvas-confetti": "^1.9.0",
    "canvas-confetti": "^1.9.4",
    "clsx": "^2.1.1",
    "lucide-react": "^1.16.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "tailwind-merge": "^2.6.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.1",
    "autoprefixer": "^10.4.20",
    "postcss": "^8.4.47",
    "tailwindcss": "^4.0.0",
    "typescript": "^5.5.3",
    "vite": "^5.4.2"
  }
}<h1>مرحبًا بك في SkillBridge</h1>
<button>ابدأ الآن</button>{
  "lockfileVersion": 2,
  "configVersion": 1,
  "workspaces": {
    "": {
      "dependencies": {
        "@types/canvas-confetti": "^1.9.0",
        "canvas-confetti": "^1.9.4",
        "clsx": "^2.1.1",
        "lucide-react": "^1.69.0",
        "tailwind-merge": "^3.7.0",
      },
    },
  },
  "packages": {
    "@types/canvas-confetti": ["@types/canvas-confetti@1.9.0", "", {}, "sha512-aBGj/dULrimR1XDZLtG9JwxX1b4HPRF6CX9Yfwh3NvstZEm1ZL7RBnel4keCPSqs1ANRu1u2Aoz9R+VmtjYuTg=="],

    "canvas-confetti": ["canvas-confetti@1.9.4", "", {}, "sha512-yxQbJkAVrFXWNbTUjPqjF7G+g6pDotOUHGbkZq2NELZUMDpiJ85rIEazVb8GTaAptNW2miJAXbs1BtioA251Pw=="],

    "clsx": ["clsx@2.1.1", "", {}, "sha512-eYm0QWBtUrBWZWG0d386OGAw16Z995PiOVo2B7bjWSbHedGl5e0ZWaq65kOGgUSNesEIDkB9ISbTg/JK9dhCZA=="],

    "lucide-react": ["lucide-react@1.69.0", "", { "peerDependencies": { "@types/react": "*", "react": "^16.5.1 || ^17.0.0 || ^18.0.0 || ^19.0.0" }, "optionalPeers": ["@types/react"] }, "sha512-UTFECm4yEgkgMN0kfLuxWcmlk+4u02Jrqehgk3ZXRx/Ud68OpP7hjkp67bvkBHmIpMaZCIveF1QDYeupO7XmYQ=="],

    "react": ["react@19.3.1", "", {}, "sha512-QNhWdt7nrgVWWQG58QuGsAR3jv3Hbe4mb4vz7w2csnHavciZJgda1CPNaldF6eVxv90ud3jUXpKlHL69gO38yw=="],

    "tailwind-merge": ["tailwind-merge@3.7.0", "", {}, "sha512-XPPUyAc+cvspz3lHTcR/QgPfW2A0lv/xQNIjX3HGhLR+Nq2lHaLq5MtTesHn8GUr3W3DguT2KT5x3NVgRtYwmA=="],
  }
}4698d01f3088296aa8fb616283a96000fc28ca20steps.lengthactiveStep.idstep.completedstep.ids.id<h1 align="center">Run JavaScript <a href="https://nodejs.org/en/download">Everywhere</a>.</h1><br>

<p align="center">
  <a href="https://nodejs.org/">
    <img src="https://avatars.githubusercontent.com/u/9950313?s=200&v=4" alt="Node.js logo" height="140">
  </a>
</p>

<p align="center">
  Node.js® is a free, open-source, cross-platform JavaScript run-time environment—<br> that lets developers write command line tools and server-side scripts outside of a browser.
</p>

<p align="center">
  <a href="https://nodejs.org/en/download">Get Node.js® ✨</a>
  ·
  <a href="https://github.com/nodejs/node/issues/new/choose">Report a bug on Node.js 🐞</a>
  ·
  <a href="https://nodejs.org/en/get-involved">Contribute to Node.js 🫶</a>
  ·
  <a href="https://openjsf.org/certification/">Get Certified 🎓</a>
</p>

----

#### 👋 Contributing to Node.js.

<sub>Node.js is an open-source project, and it's always looking for new contributions. From documentation, translation, contributing to our infrastructure or reporting a bug; any contribution is valued and welcome. Are you interested in contributing to Node.js? Give a read to our [Governance Model](https://github.com/nodejs/node/blob/main/GOVERNANCE.md) and the numerous ways you can [Get Involved](https://nodejs.org/en/get-involved) with Node.js!</sub>

#### 🦺 Help us making this Community safe.

<sub>The Node.js GitHub org(anization) follows the [OpenJS Foundation](https://github.com/openjs-foundation/cross-project-council/blob/main/CODE_OF_CONDUCT.md) and [Node.js's Code of Conduct](https://github.com/nodejs/admin/blob/HEAD/CODE_OF_CONDUCT.md). Please abide by these Codes of Conduct when interacting with all repositories under the Node.js umbrella and when interacting with people.</sub>

#### 👾 Reporting Security Incidents.

<sub>Please be mindful that security-related issues should be reported through our [Security Policy](https://github.com/nodejs/node/security/policy) as security-related issues and vulnerabilities can be exploited and we request confidentiality whenever possible.</sub>https://github.com/ant-design/ant-design.wiki.git<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <!-- 引入样式 -->
    <link rel="stylesheet" href="https://npmcdn.com/antd/dist/antd.css">
    <!-- Polyfills -->
    <!--[if lt IE 10]>
    <script src="https://npmcdn.com/es5-shim@4.5.8/es5-shim.js"></script>
    <script src="https://npmcdn.com/es5-shim@4.5.8/es5-sham.js"></script>
    <script src="https://as.alipayobjects.com/g/component/??console-polyfill/0.2.2/index.js,html5shiv/3.7.2/html5shiv.min.js,media-match/2.0.2/media.match.min.js"></script>
    <script src="https://npmcdn.com/jquery@1.x"></script>
    <![endif]-->
    <script src="https://npmcdn.com/react@0.14.8/dist/react"></script>
    <script src="https://npmcdn.com/react-dom@0.14.8/dist/react-dom"></script>
    <script src="https://npmcdn.com/antd/dist/antd.js"></script>
    <style>body { margin: 100px; }</style>
  </head>
  <body>
    <div id="example"></div>
  </body>
  <script>
    ReactDOM.render(
      React.createElement(antd.DatePicker),
      document.getElementById('example')
    );
  </script>
</html>https://npmcdn.com/es5-shim@4.5.8/es5-shim.jshttps://npmcdn.com/antd/dist/antd.csshttps://npmcdn.com/es5-shim@4.5.8/es5-sham.jshttps://as.alipayobjects.com/g/component/??console-polyfill/0.2.2/index.js,html5shiv/3.7.2/html5shiv.min.js,media-match/2.0.2/media.match.min.jshttps://npmcdn.com/react@0.14.8/dist/reacthttps://npmcdn.com/jquery@1.xhttps://npmcdn.com/react-dom@0.14.8/dist/react-domhttps://npmcdn.com/antd/dist/antd.js$ npm test components/button/__tests__/index.test.js$ npm update && npm run deploy
<!--import React, { useState } from 'react';
import { StepInfo } from '../types';
import { CheckCircle2, Circle, ArrowRight, ArrowLeft, Play, Sparkles } from 'lucide-react';

interface TutorialViewerProps {
  steps: StepInfo[];
  currentStepId: number;
  setCurrentStepId: (id: number) => void;
  lang: 'en' | 'ar';
  onGoToSimulator: () => void;
}

export const TutorialViewer: React.FC<TutorialViewerProps> = ({
  steps,
  currentStepId,
  setCurrentStepId,
  lang,
  onGoToSimulator,
}) => {
  const activeStep = steps.find((s) => s.id === currentStepId) || steps[0];

  return (
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
      <div className="grid grid-cols-1 lg:grid-cols-4 gap-8">
        {/* Sidebar Steps List */}
        <div className="lg:col-span-1 space-y-3">
          <div className="bg-slate-900 border border-slate-800 rounded-xl p-4 shadow-lg">
            <h3 className="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-3 px-2">
              {lang === 'ar' ? 'خطوات الدورة' : 'Course Steps'}
            </h3>
            <div className="space-y-1">
              {steps.map((step) => {
                const isActive = step.id === currentStepId;
                return (
                  <button
                    key={step.id}
                    onClick={() => setCurrentStepId(step.id)}
                    className={`w-full text-left rtl:text-right px-3 py-2.5 rounded-lg text-sm font-medium transition-all flex items-center space-x-3 rtl:space-x-reverse ${
                      isActive
                        ? 'bg-indigo-600 text-white shadow-md shadow-indigo-600/30'
                        : step.completed
                        ? 'bg-slate-800/80 text-emerald-400 hover:bg-slate-800'
                        : 'text-slate-300 hover:bg-slate-800/60'
                    }`}
                  >
                    {step.completed ? (
                      <CheckCircle2 className={`w-4 h-4 shrink-0 ${isActive ? 'text-white' : 'text-emerald-400'}`} />
                    ) : (
                      <Circle className={`w-4 h-4 shrink-0 ${isActive ? 'text-indigo-200' : 'text-slate-500'}`} />
                    )}
                    <span className="truncate">{step.title}</span>
                  </button>
                );
              })}
            </div>
          </div>

          <div className="bg-gradient-to-br from-indigo-900/40 to-purple-900/40 border border-indigo-500/20 rounded-xl p-4 text-center space-y-3">
            <Sparkles className="w-8 h-8 text-indigo-400 mx-auto" />
            <h4 className="font-semibold text-slate-200 text-sm">
              {lang === 'ar' ? 'جاهز للتطبيق العملي؟' : 'Ready to Practice?'}
            </h4>
            <p className="text-xs text-slate-400">
              {lang === 'ar'
                ? 'استخدم المحاكي التفاعلي لتطبيق كل ما تعلمته خطوة بخطوة.'
                : 'Test your knowledge in our interactive GitHub repository simulator.'}
            </p>
            <button
              onClick={onGoToSimulator}
              className="w-full py-2 bg-indigo-600 hover:bg-indigo-500 text-white text-sm font-semibold rounded-lg shadow transition-all flex items-center justify-center space-x-2 rtl:space-x-reverse"
            >
              <Play className="w-4 h-4 fill-current" />
              <span>{lang === 'ar' ? 'افتح المحاكي الآن' : 'Launch Simulator'}</span>
            </button>
          </div>
        </div>

        {/* Main Step Content */}
        <div className="lg:col-span-3">
          <div className="bg-slate-900 border border-slate-800 rounded-xl p-6 sm:p-8 shadow-xl space-y-6">
            <div className="flex items-center justify-between border-b border-slate-800 pb-4">
              <div className="flex items-center space-x-3 rtl:space-x-reverse">
                <span className="px-3 py-1 bg-indigo-500/20 text-indigo-400 text-xs font-semibold rounded-full border border-indigo-500/30">
                  Step {activeStep.id} of {steps.length}
                </span>
                <h2 className="text-xl sm:text-2xl font-bold text-slate-100">
                  {activeStep.title}
                </h2>
              </div>
              {activeStep.completed && (
                <span className="flex items-center space-x-1.5 rtl:space-x-reverse text-emerald-400 text-xs font-medium bg-emerald-500/10 px-3 py-1 rounded-full border border-emerald-500/20">
                  <CheckCircle2 className="w-4 h-4" />
                  <span>{lang === 'ar' ? 'مكتمل' : 'Completed'}</span>
                </span>
              )}
            </div>

            {/* Markdown rendered content approximation */}
            <div className="prose prose-invert max-w-none text-slate-300 space-y-4 leading-relaxed">
              {activeStep.content.split('\n\n').map((paragraph, idx) => {
                if (paragraph.startsWith('##')) {
                  return <h3 key={idx} className="text-lg font-bold text-indigo-300 mt-4">{paragraph.replace('##', '')}</h3>;
                }
                if (paragraph.startsWith('###')) {
                  return <h4 key={idx} className="font-semibold text-slate-200 mt-3">{paragraph.replace('###', '')}</h4>;
                }
                if (paragraph.startsWith('- ')) {
                  return (
                    <ul key={idx} className="list-disc pl-5 space-y-1">
                      {paragraph.split('\n').map((item, i) => (
                        <li key={i} className="text-sm text-slate-300">{item.replace('- ', '')}</li>
                      ))}
                    </ul>
                  );
                }
                if (paragraph.includes('1. ')) {
                  return (
                    <ol key={idx} className="list-decimal pl-5 space-y-2 text-sm text-slate-300">
                      {paragraph.split('\n').map((item, i) => (
                        <li key={i}>{item.replace(/^\d+\.\s/, '')}</li>
                      ))}
                    </ol>
                  );
                }
                return <p key={idx} className="text-sm sm:text-base">{paragraph}</p>;
              })}
            </div>

            {/* Bottom Pagination */}
            <div className="flex items-center justify-between pt-6 border-t border-slate-800">
              <button
                disabled={currentStepId === 1}
                onClick={() => setCurrentStepId(currentStepId - 1)}
                className={`flex items-center space-x-2 rtl:space-x-reverse px-4 py-2 rounded-lg text-sm font-medium transition-all ${
                  currentStepId === 1
                    ? 'bg-slate-800/40 text-slate-600 cursor-not-allowed'
                    : 'bg-slate-800 text-slate-200 hover:bg-slate-700'
                }`}
              >
                <ArrowLeft className="w-4 h-4 rtl:rotate-180" />
                <span>{lang === 'ar' ? 'السابق' : 'Previous Step'}</span>
              </button>

              <button
                onClick={() => {
                  if (currentStepId < steps.length) {
                    setCurrentStepId(currentStepId + 1);
                  } else {
                    onGoToSimulator();
                  }
                }}
                className="flex items-center space-x-2 rtl:space-x-reverse px-5 py-2 rounded-lg text-sm font-semibold bg-indigo-600 hover:bg-indigo-500 text-white shadow transition-all"
              >
                <span>{currentStepId === steps.length ? (lang === 'ar' ? 'ابدأ المحاكي' : 'Start Simulator') : (lang === 'ar' ? 'التالي' : 'Next Step')}</span>
                <ArrowRight className="w-4 h-4 rtl:rotate-180" />
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};{
  "name": "skillbridge-github-learning",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite --host 0.0.0.0 --port 3000",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "@types/canvas-confetti": "^1.9.0",
    "canvas-confetti": "^1.9.4",
    "clsx": "^2.1.1",
    "lucide-react": "^1.16.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "tailwind-merge": "^2.6.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.1",
    "autoprefixer": "^10.4.20",
    "postcss": "^8.4.47",
    "tailwindcss": "^4.0.0",
    "typescript": "^5.5.3",
    "vite": "^5.4.2"
  }
}<h1>مرحبًا بك في SkillBridge</h1>
<button>ابدأ الآن</button>{
  "lockfileVersion": 2,
  "configVersion": 1,
  "workspaces": {
    "": {
      "dependencies": {
        "@types/canvas-confetti": "^1.9.0",
        "canvas-confetti": "^1.9.4",
        "clsx": "^2.1.1",
        "lucide-react": "^1.69.0",
        "tailwind-merge": "^3.7.0",
      },
    },
  },
  "packages": {
    "@types/canvas-confetti": ["@types/canvas-confetti@1.9.0", "", {}, "sha512-aBGj/dULrimR1XDZLtG9JwxX1b4HPRF6CX9Yfwh3NvstZEm1ZL7RBnel4keCPSqs1ANRu1u2Aoz9R+VmtjYuTg=="],

    "canvas-confetti": ["canvas-confetti@1.9.4", "", {}, "sha512-yxQbJkAVrFXWNbTUjPqjF7G+g6pDotOUHGbkZq2NELZUMDpiJ85rIEazVb8GTaAptNW2miJAXbs1BtioA251Pw=="],

    "clsx": ["clsx@2.1.1", "", {}, "sha512-eYm0QWBtUrBWZWG0d386OGAw16Z995PiOVo2B7bjWSbHedGl5e0ZWaq65kOGgUSNesEIDkB9ISbTg/JK9dhCZA=="],

    "lucide-react": ["lucide-react@1.69.0", "", { "peerDependencies": { "@types/react": "*", "react": "^16.5.1 || ^17.0.0 || ^18.0.0 || ^19.0.0" }, "optionalPeers": ["@types/react"] }, "sha512-UTFECm4yEgkgMN0kfLuxWcmlk+4u02Jrqehgk3ZXRx/Ud68OpP7hjkp67bvkBHmIpMaZCIveF1QDYeupO7XmYQ=="],

    "react": ["react@19.3.1", "", {}, "sha512-QNhWdt7nrgVWWQG58QuGsAR3jv3Hbe4mb4vz7w2csnHavciZJgda1CPNaldF6eVxv90ud3jUXpKlHL69gO38yw=="],

    "tailwind-merge": ["tailwind-merge@3.7.0", "", {}, "sha512-XPPUyAc+cvspz3lHTcR/QgPfW2A0lv/xQNIjX3HGhLR+Nq2lHaLq5MtTesHn8GUr3W3DguT2KT5x3NVgRtYwmA=="],
  }
}4698d01f3088296aa8fb616283a96000fc28ca20steps.lengthactiveStep.idstep.completedstep.ids.id<h1 align="center">Run JavaScript <a href="https://nodejs.org/en/download">Everywhere</a>.</h1><br>

<p align="center">
  <a href="https://nodejs.org/">
    <img src="https://avatars.githubusercontent.com/u/9950313?s=200&v=4" alt="Node.js logo" height="140">
  </a>
</p>

<p align="center">
  Node.js® is a free, open-source, cross-platform JavaScript run-time environment—<br> that lets developers write command line tools and server-side scripts outside of a browser.
</p>

<p align="center">
  <a href="https://nodejs.org/en/download">Get Node.js® ✨</a>
  ·
  <a href="https://github.com/nodejs/node/issues/new/choose">Report a bug on Node.js 🐞</a>
  ·
  <a href="https://nodejs.org/en/get-involved">Contribute to Node.js 🫶</a>
  ·
  <a href="https://openjsf.org/certification/">Get Certified 🎓</a>
</p>

----

#### 👋 Contributing to Node.js.

<sub>Node.js is an open-source project, and it's always looking for new contributions. From documentation, translation, contributing to our infrastructure or reporting a bug; any contribution is valued and welcome. Are you interested in contributing to Node.js? Give a read to our [Governance Model](https://github.com/nodejs/node/blob/main/GOVERNANCE.md) and the numerous ways you can [Get Involved](https://nodejs.org/en/get-involved) with Node.js!</sub>

#### 🦺 Help us making this Community safe.

<sub>The Node.js GitHub org(anization) follows the [OpenJS Foundation](https://github.com/openjs-foundation/cross-project-council/blob/main/CODE_OF_CONDUCT.md) and [Node.js's Code of Conduct](https://github.com/nodejs/admin/blob/HEAD/CODE_OF_CONDUCT.md). Please abide by these Codes of Conduct when interacting with all repositories under the Node.js umbrella and when interacting with people.</sub>

#### 👾 Reporting Security Incidents.

<sub>Please be mindful that security-related issues should be reported through our [Security Policy](https://github.com/nodejs/node/security/policy) as security-related issues and vulnerabilities can be exploited and we request confidentiality whenever possible.</sub>e1d9ff24277f21efb55158bffc41f1a0f4f3e360
**ghlef/.github** is a ✨ _special_ ✨ repository because its `profile/README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
